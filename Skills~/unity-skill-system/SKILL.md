---
name: unity-skill-system
description: Create, implement and manage in-game skills (skill tree nodes, perks, talents, passive upgrades, unlockable moves) in a Unity project that uses the SkillSystem package (com.emreemiroglu.skillsystem). Use whenever the user wants to add a new skill (e.g. "add a DoubleJump skill", "make a +20 max health perk", "build a talent tree"), write or change skill logic, add data fields to a skill (cost, icon, prerequisites, bonus values), lock/unlock skills or change their state at runtime with SkillManager (Locked, Unlockable, Unlocked), check prerequisites, spend currency to unlock, save and load unlocked skills, wire SkillManager into VContainer, SignalBus or a bootstrap MonoBehaviour, fix skills missing in IL2CPP builds, debug skills that silently do nothing, TryGetSkill returning false, SkillData being null inside a skill, AmbiguousMatchException / TargetInvocationException / "Object of type ... cannot be converted to type ..." from InitializeSkill, or "Create Skill ScriptableObject" doing nothing, or write tests for skills. Also use when the code references BaseSkill<T>, SkillData, ISkillLogic, SkillState, SkillManager, SkillCreator, SkillDataGenerator, SkillClassGenerator or the SkillSystem.Runtime namespace. (This is about the game's skill system, not about Claude Agent Skills.)
---

# Unity SkillSystem

> Terminology: in this document a **skill** is an in-game skill of the SkillSystem package
> (a skill-tree node, perk or talent). It has nothing to do with this file being a *Claude
> Agent Skill*.

SkillSystem (`com.emreemiroglu.skillsystem`, Unity 6000.2+) is a small data-driven framework
for **unlockable** skills. Every skill is **three things tied together by one name**
(`{Name}`, e.g. `DoubleJump`):

| Piece | Type / location | Role |
|---|---|---|
| `{Name}Data` | `ScriptableObject` deriving `SkillData`, file in `Assets/SkillSystem/Runtime/Data/` | Tunable data (cost, bonus values, icon…) |
| `{Name}Data.asset` | Instance of the above in `Assets/Resources/SkillSystem/`, with **`SkillName = "{Name}"`** | The asset the runtime loads |
| `{Name}Skill` | Plain C# class deriving `BaseSkill<{Name}Data>`, file in `Assets/SkillSystem/Runtime/Skills/` | The logic: `Initialize` / `ChangeState` |

`SkillManager` (static) loads the assets, finds the logic class **by name via reflection**,
creates **one shared instance per skill name** and forwards `Initialize` / `ChangeState` to it.
A skill has a `SkillState`: `Locked` (default), `Unlockable`, `Unlocked`. The package does
**not** enforce transitions, check prerequisites, spend currency, raise events or save
anything — that is the game's code (see the skill-tree examples).

## Hard rules (the runtime depends on them)

1. **Check installation and assembly references first.**
   - Installed? Look for `com.emreemiroglu.skillsystem` in `Packages/manifest.json` (or
     `packages-lock.json`), or for `Assets/SkillSystem/Runtime/SkillSystem.Runtime.asmdef` if it
     was imported as a `.unitypackage`. If missing, tell the user to add it via
     *Package Manager → Add package from git URL* → `https://github.com/Emre-Emiroglu/SkillSystem.git`.
   - Assembly `SkillSystem.Runtime` is auto-referenced, so `Assembly-CSharp` sees it. Code in its
     **own asmdef** must list `"SkillSystem.Runtime"` in `references` (editor/test code that uses
     the generators also `"SkillSystem.Editor"`), otherwise `CS0246 ... 'SkillSystem' could not be found`.
2. **Never edit the package.** It is read-only under `Packages/` / `Library/PackageCache/`. Need
   more (state getter, events, prerequisites, saving)? Add it in a project-side base class or
   service (see `references/api.md#extending-without-editing-the-package`).
3. **Naming:** the logic class must be named exactly `{Name}Skill`, the data class `{Name}Data`,
   and the asset's `SkillName` field exactly `{Name}` (case-sensitive, no spaces). Do **not**
   end `{Name}` with "Skill": a skill named `DashSkill` needs a class `DashSkillSkill` (the
   package's own tests use the name `TestSkill` → `TestSkillSkill`). The manager looks up
   `skillName + "Skill"` by simple type name across all loaded assemblies (namespace ignored),
   keeping only non-abstract classes with a public parameterless constructor that implement
   `ISkillLogic<T>`; the first match wins, so never have two such classes with the same name.
4. **Asset location:** the `.asset` must be inside a `Resources/SkillSystem/` folder (loaded with
   `Resources.LoadAll<SkillData>("SkillSystem")`, subfolders included). Assets with an empty
   `SkillName` are ignored; with a duplicate `SkillName` the last loaded one silently wins. The
   asset *file* name does not matter; `SkillName` does. The asset's type must be the skill's
   `TSkillData` (an asset of `DashData` named "DoubleJump" → `ArgumentException` on `InitializeSkill`).
5. **Initialization order:** call `SkillManager.InitializeManager()` once per Play session
   before anything else (calling it again **drops every instance and its state**), then
   `SkillManager.InitializeSkill(name)` for each skill you use. Without `InitializeSkill` the
   instance still exists (it is created lazily by `TryGetSkill`/`ChangeSkillState`) but its
   `SkillData` field is `null`.
6. **Everything fails silently.** Unknown name, missing asset, missing class, not initialized:
   `InitializeSkill`/`ChangeSkillState` just return, `TryGetSkill` returns `false`. There are no
   log messages. Always check `TryGetSkill`'s return value and log in *your* code.
7. **One instance per skill name, shared by everyone.** Skills are global (e.g. the player's
   skill tree), not per character and not pooled. For per-character values, keep them in the
   character, and use the skill only as "is it unlocked / what does it grant".
8. **Skill classes are plain C# objects, not MonoBehaviours**, with a public parameterless
   constructor (created with `Activator.CreateInstance`). `Initialize` and `ChangeState` are
   called **by reflection by method name**: don't add overloads named `Initialize` or
   `ChangeState` (→ `AmbiguousMatchException`), and exceptions thrown inside them arrive wrapped
   in `TargetInvocationException` (read `InnerException`).
9. **Always call `base.Initialize(skillData)` / `base.ChangeState(newSkillState)`** in overrides —
   they set the protected `SkillData` / `SkillState` fields.
10. **The state is not readable from outside.** `SkillState` is a `protected` field. Add a public
    getter in the skill (or a project base class): `public SkillState State => SkillState;`, then
    `SkillManager.TryGetSkill(name, out _, out object o) && o is DoubleJumpSkill s ? s.State : …`.
    `ChangeSkillState` accepts any transition (even `Unlocked → Locked`); validate in your code.
11. **Mark skill classes with `[Preserve]`** (`using UnityEngine.Scripting;`). They are only
    created and called via reflection, so a managed stripping level above *Minimal* can remove
    them (skill works in the Editor, `TryGetSkill` returns `false` in the build). The generator
    does not add it; the templates do.
12. **Follow the package's code style** in code you write next to it: `sealed` classes,
    `#region Fields / Getters / Core / Executes` blocks, `[SerializeField] private` `camelCase`
    fields exposed through read-only properties, `_camelCase` private fields, expression bodies
    for one-liners.

## Workflow: creating a new skill

Decide `{Name}` in PascalCase, a valid C# identifier with no spaces and not ending in "Skill"
(the editor window only trims and removes spaces; it doesn't validate).

### Step 1 — Generate the two classes

Either ask the user to use **Tools → Skill Creator → "Generate Skill Classes"**, or, when editing
files directly, write them from the templates (same output as the generator, plus `[Preserve]`):

- `templates/SkillData.cs.txt` → `Assets/SkillSystem/Runtime/Data/{Name}Data.cs`
- `templates/Skill.cs.txt` → `Assets/SkillSystem/Runtime/Skills/{Name}Skill.cs`

Replace `__NAME__` with `{Name}`. Keep the namespaces `SkillSystem.Runtime.Data` and
`SkillSystem.Runtime.Skills` unless the project already uses others (the lookup ignores
namespaces and folders, so files may be moved). Check first that neither file exists — the
generator silently skips existing files, and you must never overwrite the user's logic.

### Step 2 — Add data fields and logic

Add `[SerializeField] private` fields + read-only properties to `{Name}Data` and read them in the
skill through the inherited `SkillData` field (typed as `{Name}Data`). React to unlocking in
`ChangeState` (e.g. grant the bonus when `newSkillState == SkillState.Unlocked`). For fields every
skill shares (cost, icon, description, prerequisites) use a project base class between
`SkillData` and `{Name}Data` — see `references/examples.md#3-skill-tree-shared-base-classes`.

### Step 3 — Create the asset (needs Unity to have compiled the new data class)

1. Tell the user: in **Tools → Skill Creator**, type the same name and press
   **"Create Skill ScriptableObject"** → `Assets/Resources/SkillSystem/{Name}Data.asset` with
   `SkillName` filled in, selected and pinged. Pressing it before Unity has compiled the new class
   does **nothing** (no error).
2. Or: **Assets → Create → SkillSystem → SkillData → {Name}Data**, save it under
   `Assets/Resources/SkillSystem/`, then set **Skill Name** to `{Name}` in the Inspector.
3. From editor code / tests: `SkillSystem.Editor.Generators.SkillDataGenerator.CreateSo("{Name}");`

Don't hand-write `.asset` YAML unless you read the script GUID from `{Name}Data.cs.meta`.
Always end by telling the user which manual Unity step is still required.

### Step 4 — Use it at runtime

```csharp
using SkillSystem.Runtime.Data;
using SkillSystem.Runtime.Enums;
using SkillSystem.Runtime.Managers;
using SkillSystem.Runtime.Skills;

SkillManager.InitializeManager();                              // once, e.g. bootstrap Awake / entry point
SkillManager.InitializeSkill("DoubleJump");                    // creates the instance, Initialize(data)
SkillManager.ChangeSkillState("DoubleJump", SkillState.Unlocked);

if (SkillManager.TryGetSkill("DoubleJump", out SkillData data, out object instance) &&
    instance is DoubleJumpSkill doubleJump && doubleJump.IsUnlocked)
{
    // typed access to your own public members; data is the DoubleJumpData asset
}
```

There is no API to list skills or read states: enumerate the same assets yourself
(`Resources.LoadAll<SkillData>("SkillSystem")`) or keep a list in a settings asset.

Full API semantics and edge cases: `references/api.md`. Complete examples (passive stat perk,
unlockable move, skill tree with prerequisites and currency, saving, VContainer + SignalBus,
bootstrap without DI, tests): `references/examples.md`.

## Quick reference

```csharp
// Assets/SkillSystem/Runtime/Data/MaxHealthUpData.cs
[CreateAssetMenu(fileName = "MaxHealthUpData", menuName = "SkillSystem/SkillData/MaxHealthUpData")]
public sealed class MaxHealthUpData : SkillData
{
    [SerializeField, Min(0)] private int bonusHealth = 20;
    public int BonusHealth => bonusHealth;
}

// Assets/SkillSystem/Runtime/Skills/MaxHealthUpSkill.cs
[Preserve]
public sealed class MaxHealthUpSkill : BaseSkill<MaxHealthUpData>
{
    public SkillState State => SkillState;
    public int BonusHealth => SkillState == SkillState.Unlocked ? SkillData.BonusHealth : 0;

    public override void Initialize(MaxHealthUpData skillData) => base.Initialize(skillData);
    public override void ChangeState(SkillState newSkillState) => base.ChangeState(newSkillState);
}
```

## Troubleshooting

The package logs nothing, so most problems are "nothing happens".

| Symptom | Cause → fix |
|---|---|
| `TryGetSkill` returns `false` / `InitializeSkill` does nothing | `InitializeManager()` not called this Play session; asset not under `Resources/SkillSystem/`; asset's `SkillName` ≠ the name passed (spelling/case, trailing space); no class named exactly `{Name}Skill`; project has compile errors. |
| Works in the Editor, not in the build | Skill class stripped (only used via reflection): add `[Preserve]` (rule 11) or a `link.xml`. Also check the asset really is in a `Resources` folder that ships. |
| `NullReferenceException` on `SkillData` inside the skill | `InitializeSkill(name)` never called for it (instance created lazily by `ChangeSkillState`/`TryGetSkill`), or the `Initialize` override doesn't call `base.Initialize`. |
| State is always `Locked` | `ChangeState` override without `base.ChangeState`, or `InitializeManager()` was called again (it resets all instances). |
| State lost between sessions | The package doesn't persist; save/restore states yourself (examples §4). |
| `AmbiguousMatchException: Ambiguous match found` | The skill class has more than one public `Initialize` or `ChangeState` method; rename the extra one. |
| `TargetInvocationException: Exception has been thrown by the target of an invocation` | Your `Initialize`/`ChangeState` threw; the real error is in `InnerException` (see the console's full stack). |
| `ArgumentException: Object of type 'XData' cannot be converted to type 'YData'` | The asset with `SkillName = "Y"` is of type `XData`; create it from `YData`. |
| `ArgumentNullException ... key` | `null` skill name passed to the manager. |
| Wrong skill / wrong data used | Two assets share a `SkillName` (last one wins), or a class `{Name}Skill` exists twice in different namespaces (first found wins). |
| "Create Skill ScriptableObject" does nothing | `{Name}Data` not compiled yet (wait for the recompile), compile errors, or the asset already exists. |
| "Generate Skill Classes" does nothing | The `.cs` files already exist (never overwritten), or the name field is empty. |
| Generated class doesn't compile | The name isn't a valid identifier (`-`, leading digit, keyword…); delete both files and regenerate. |
| Game asmdef can't see `{Name}Skill` | Generated files are in `Assembly-CSharp` (UPM install) — asmdefs can't reference it. See `references/api.md#file-and-assembly-layout`. |

## Tests

The package ships tests that use a skill named `TestSkill` (they expect
`Assets/Resources/SkillSystem/TestSkillData.asset` and the class `TestSkillSkill`). Skill classes
can be unit-tested without the manager (`new XSkill()` + `ScriptableObject.CreateInstance<XData>()`);
manager tests need the asset in `Resources/SkillSystem/` and call `InitializeManager()` in
`[SetUp]`. Test asmdefs reference `SkillSystem.Runtime` (+ `SkillSystem.Editor` for generators),
`UnityEngine.TestRunner`, `UnityEditor.TestRunner` and `nunit.framework.dll`; they cannot
reference `Assembly-CSharp`. See `references/examples.md#8-tests`.
