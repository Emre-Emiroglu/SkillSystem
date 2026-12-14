# SkillSystem API reference

Package: `com.emreemiroglu.skillsystem` · Assemblies: `SkillSystem.Runtime` (auto-referenced, no
dependencies), `SkillSystem.Editor` (editor-only, references `SkillSystem.Runtime`).

"Skill" here always means an in-game skill of this package, not a Claude Agent Skill.

## Contents
- [Runtime types](#runtime-types)
- [SkillManager](#skillmanager)
- [Lifecycle](#lifecycle)
- [Editor window and generators](#editor-window-and-generators)
- [File and assembly layout](#file-and-assembly-layout)
- [Build safety (code stripping)](#build-safety-code-stripping)
- [Extending without editing the package](#extending-without-editing-the-package)
- [Testing](#testing)

## Runtime types

### `SkillSystem.Runtime.Data.SkillData` (abstract, `ScriptableObject`)
| Member | Notes |
|---|---|
| `string SkillName { get; set; }` | Serialized as `skillName` (Inspector label **Skill Name**, under the header "Skill Data Field"). Key used by `SkillManager`; must equal the `{Name}` prefix of the classes. The setter exists for the generator; don't change it at runtime (in the Editor that change is saved into the asset, and the manager's map is not updated). |

Subclass it (`sealed class {Name}Data : SkillData`) and add your own serialized fields. A project
base class in between (`abstract class TreeSkillData : SkillData`) is fine — the manager only
needs `SkillData`.

### `SkillSystem.Runtime.Enums.SkillState`
```csharp
public enum SkillState { Locked, Unlockable, Unlocked }   // 0, 1, 2
```
`Locked` is the default of a new instance. The meaning is up to the game; the usual one is:
`Locked` (prerequisites missing) → `Unlockable` (can be bought/learned) → `Unlocked` (active).
No transition is enforced.

### `SkillSystem.Runtime.Interfaces.ISkillLogic<in TSkillData>` where `TSkillData : SkillData`
```csharp
void Initialize(TSkillData skillData);
void ChangeState(SkillState newSkillState);
```
The manager does **not** call these through the interface; it calls the public instance methods
named `Initialize` / `ChangeState` by reflection (see [SkillManager](#skillmanager)). The
interface is what makes a class a valid skill type for the lookup (1.1.0+).

### `SkillSystem.Runtime.Skills.BaseSkill<TSkillData>` (abstract) : `ISkillLogic<TSkillData>`
| Member | Behaviour |
|---|---|
| `protected TSkillData SkillData` | Set by `Initialize`. Typed to your data class. `null` until `Initialize` ran. |
| `protected SkillState SkillState` | Set by `ChangeState`. Starts as `Locked`. No public getter. |
| `virtual void Initialize(TSkillData skillData)` | `SkillData = skillData`. Nothing else (no logs, no null check). |
| `virtual void ChangeState(SkillState newSkillState)` | `SkillState = newSkillState`. Nothing else (no event, no validation, called even if the state is unchanged). |

Inside a subclass, `SkillData` and `SkillState` refer to the fields (C# resolves the name clash
with the types), so `public SkillState State => SkillState;` compiles and works.

Implementing `ISkillLogic<T>` directly (without `BaseSkill<T>`) also works, as long as the class
is named `{Name}Skill`, is non-abstract and has a public parameterless constructor.

## SkillManager

`SkillSystem.Runtime.Managers.SkillManager` — `static class`, not thread-safe, main thread only.
Internal state: `DataMap` (name → `SkillData`) and `InstanceMap` (name → instance or `null`).
Static state survives between Play sessions when domain reload is disabled; it is only reset by
`InitializeManager()`.

| Method | Behaviour | Edge cases |
|---|---|---|
| `void InitializeManager()` | `Resources.LoadAll<SkillData>("SkillSystem")`; maps every asset with a non-blank `SkillName` by that name; then resets the instance map (every name → `null`). | Clears both maps first: **all existing instances and their states are dropped**; new instances are created on next use. Blank names skipped, duplicate names: last loaded wins. No logs. |
| `void InitializeSkill(string skillName)` | `TryGetSkill`, then invokes the instance's public `Initialize(data)` by reflection. | Unknown name / no class: silent no-op. Calling it again calls `Initialize` again on the **same** instance (state is kept unless your override resets it). Exceptions → `TargetInvocationException`; overloads → `AmbiguousMatchException`; data of the wrong type → `ArgumentException`. |
| `void ChangeSkillState(string skillName, SkillState newSkillState)` | `TryGetSkill`, then invokes the public `ChangeState(newSkillState)` by reflection. | Silent no-op if unknown. Creates the instance if needed **without** initializing it (its `SkillData` stays `null`). Same reflection exceptions as above. |
| `bool TryGetSkill(string skillName, out SkillData data, out object instance)` | `false` (both out values `null`) if the name is not in `DataMap`. Otherwise `data` is the asset; returns the cached instance, or finds the type and creates it with `Activator.CreateInstance` and caches it. | Returns `false` with `data` **set** and `instance == null` when no matching class is found. **Creates** the instance on first call (no `Initialize`). `null` name → `ArgumentNullException`. The type search scans all loaded assemblies each time there is no cached instance (cheap enough at startup; avoid it per frame for missing skills). |

Type lookup (`{Name}Skill`): simple type name equality, all assemblies of the current
`AppDomain`, first match. Since 1.1.0 only classes that are non-abstract, not open generic, have a
public parameterless constructor and implement `ISkillLogic<>` are accepted (before, an
unrelated type with the same name — e.g. a `MonoBehaviour` called `DashSkill` — could be picked).

What the manager does **not** have: a list of loaded skills, a state query, events, transition
rules, persistence, reset of a single skill, unloading. Build these in project code (below).

## Lifecycle

```
InitializeManager() ─► (instance = null for every SkillName)
        │
InitializeSkill(n) ─► create {n}Skill (once) ─► Initialize(data)      [state: Locked]
        │
ChangeSkillState(n, s) ─► ChangeState(s)   (any number of times, any order)
        │
InitializeManager() again ─► all instances dropped (states lost)
```

Typical startup: `InitializeManager()` → `InitializeSkill` for every skill → restore saved states
with `ChangeSkillState` → recompute `Locked`/`Unlockable` from prerequisites.

## Editor window and generators

Editor window: **Tools → Skill Creator** (`SkillSystem.Editor.Windows.SkillCreator`). Field
**Skill Name** (trimmed, spaces removed; no other validation). Buttons:
- **Generate Skill Classes** → `SkillDataGenerator.CreateSkillData(name)` then
  `SkillClassGenerator.CreateSkillClass(name)`.
- **Create Skill ScriptableObject** → `SkillDataGenerator.CreateSo(name)`.
Both do nothing for an empty name; neither shows a message.

Namespace `SkillSystem.Editor.Generators` (editor-only; use from `Editor` folders/asmdefs or tests):

| Method | Effect |
|---|---|
| `SkillDataGenerator.CreateSkillData(string skillName)` | Ensures `Assets/Resources/SkillSystem/` and `Assets/SkillSystem/Runtime/Data/` exist; writes `{name}Data.cs` (`sealed`, `[CreateAssetMenu(fileName = "{name}Data", menuName = "SkillSystem/SkillData/{name}Data")]`, namespace `SkillSystem.Runtime.Data`); `AssetDatabase.Refresh()`. Skips silently if the file exists. |
| `SkillClassGenerator.CreateSkillClass(string skillName)` | Ensures `Assets/SkillSystem/Runtime/Skills/` exists; writes `{name}Skill.cs` (`sealed`, `BaseSkill<{name}Data>`, overrides of `Initialize`/`ChangeState` with TODOs, namespace `SkillSystem.Runtime.Skills`, **no** `[Preserve]`); refresh. Skips silently if the file exists. |
| `SkillDataGenerator.CreateSo(string skillName)` | Skips if `Assets/Resources/SkillSystem/{name}Data.asset` exists. Finds a `MonoScript` with `AssetDatabase.FindAssets("{name}Data t:MonoScript")` (takes the first result — a name search, so a script like `{name}DataExtra` could match first), creates an instance of its class, sets `SkillName = name`, saves the asset, selects and pings it. Silently returns if no script is found or its class isn't compiled yet. |

`CreateSo` cannot work in the same editor tick as `CreateSkillData`: the new class needs a domain
reload first.

## File and assembly layout

```
Assets/
├─ SkillSystem/Runtime/
│  ├─ Data/{Name}Data.cs          // data class (generated, then edited)
│  └─ Skills/{Name}Skill.cs       // logic class (generated, then edited)
└─ Resources/SkillSystem/
   └─ {Name}Data.asset            // SkillName = "{Name}"
```

Which assembly the generated files compile into depends on how the package was installed:
- **UPM (git URL):** the package lives in `Packages/`, so `Assets/SkillSystem/Runtime/` has no
  asmdef → `Assembly-CSharp`. Generated classes can use any auto-referenced assembly, but code in
  the user's own asmdefs **cannot** reference them. Either add an asmdef in
  `Assets/SkillSystem/Runtime/` (referencing `SkillSystem.Runtime` and whatever the skills use) and
  reference it from gameplay asmdefs, or keep interacting through names + `object` instances +
  project interfaces defined in a referenced assembly.
- **`.unitypackage`:** the package itself is in `Assets/SkillSystem/` with
  `Runtime/SkillSystem.Runtime.asmdef`, so generated classes compile **into `SkillSystem.Runtime`**.
  They can't reference `Assembly-CSharp` or other assemblies (that asmdef has no references), so
  project base classes the skills derive from must live there too (or the files must be moved).

The runtime finds classes by type name in any assembly and `CreateSo` finds scripts anywhere,
so generated files may be moved to another folder/assembly after generation.

## Build safety (code stripping)

Skill classes are only reached through `Activator.CreateInstance` and `MethodInfo.Invoke`, so
managed code stripping above *Minimal* may remove them or their methods. Protect them with
`[UnityEngine.Scripting.Preserve]` on every skill class (the templates do this), or a `link.xml`
in `Assets/`:

```xml
<linker>
  <assembly fullname="SkillSystem.Runtime" preserve="all"/>
  <!-- UPM install: generated skills are in Assembly-CSharp -->
  <assembly fullname="Assembly-CSharp">
    <namespace fullname="SkillSystem.Runtime.Skills" preserve="all"/>
  </assembly>
</linker>
```

## Extending without editing the package

The package is read-only (UPM) or should be treated as such (`.unitypackage`, to allow updates).
Add what is missing in project code:

- **State getter / shared fields:** a project base class
  `abstract class TreeSkill<TData> : BaseSkill<TData>, ITreeSkill where TData : TreeSkillData`
  exposing `State`, plus a non-generic interface so services can read any skill instance
  (examples §3).
- **Typed access:**
  ```csharp
  public static class SkillManagerExtensions
  {
      public static bool TryGetSkill<TSkill>(string skillName, out TSkill skill) where TSkill : class
      {
          skill = SkillManager.TryGetSkill(skillName, out _, out object instance) ? instance as TSkill : null;
          return skill != null;
      }
  }
  ```
- **Rules, currency, events, saving:** a skill tree service that is the only place calling
  `ChangeSkillState` (examples §3–§5).
- **List of skills:** `Resources.LoadAll<SkillData>("SkillSystem")` (same assets the manager
  uses) or a settings asset with an explicit list.

## Testing

- Skill classes are plain C# → unit-test them directly:
  `var skill = new MaxHealthUpSkill(); skill.Initialize(ScriptableObject.CreateInstance<MaxHealthUpData>());`
  (destroy the data with `Object.DestroyImmediate` in `[TearDown]`).
- Manager tests need the asset in `Resources/SkillSystem/` and `SkillManager.InitializeManager()`
  in `[SetUp]` (resets all instances, so tests don't leak state into each other).
- Test asmdefs can't reference `Assembly-CSharp`; reach generated classes through the manager,
  reflection (like the package's tests read the `SkillState` field) or an interface defined in a
  referenced assembly.
- The package's own tests use the skill name `TestSkill`: EditMode generates `TestSkillData` /
  `TestSkillSkill` and the asset; PlayMode expects `Resources/SkillSystem/TestSkillData.asset`.
