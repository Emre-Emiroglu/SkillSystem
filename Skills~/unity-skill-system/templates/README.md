# Templates

Starting points for SkillSystem skills (in-game skills, not Claude Agent Skills). Replace the
placeholders, rename each file to `{ClassName}.cs` (e.g. `Skill.cs.txt` → `DoubleJumpSkill.cs`),
and put it in the folder given below. Never overwrite an existing file.

| Placeholder | Meaning | Example |
|---|---|---|
| `__NAME__` | Skill name, PascalCase, valid identifier, no spaces, not ending in "Skill". Must equal the asset's `SkillName`. | `DoubleJump` |
| `__NAMESPACE__` | The project's namespace for gameplay code (match neighbouring files) | `MyGame.Skills` |

| File | Becomes | Notes |
|---|---|---|
| `SkillData.cs.txt` | `Assets/SkillSystem/Runtime/Data/{Name}Data.cs` | Same as *Tools → Skill Creator* output; add serialized fields + getters |
| `Skill.cs.txt` | `Assets/SkillSystem/Runtime/Skills/{Name}Skill.cs` | Generator output plus `[Preserve]` and public `State` / `IsUnlocked` getters |
| `SkillBootstrap.cs.txt` | `SkillBootstrap` (`MonoBehaviour`) | Initialization **without** DI; one per game, in the first scene |
| `SkillEntryPoint.cs.txt` | `SkillEntryPoint` (VContainer `IInitializable`) | Initialization **with** VContainer; use instead of `SkillBootstrap` |

Use either `SkillBootstrap` or `SkillEntryPoint`, never both (`InitializeManager()` would run
twice and reset every skill's state).

After writing the classes, tell the user the editor step: once Unity has recompiled, create the
asset with *Tools → Skill Creator → Create Skill ScriptableObject* (or *Assets → Create →
SkillSystem → SkillData → {Name}Data* in `Assets/Resources/SkillSystem/` and set **Skill Name**).
