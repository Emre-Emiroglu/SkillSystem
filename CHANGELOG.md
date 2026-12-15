## [1.1.1] - 2026-12-15

### Added
- N/A

### Changed
- N/A

### Fixed
- Assembly definitions and other package assets now have their own GUIDs. In 1.1.0 they reused the GUIDs of another package (Utilities, AbilitySystem and DesignPatterns), so installing them in the same project made Unity resolve the GUID references to the wrong assembly (e.g. `error CS0234: The type or namespace name 'Runtime' does not exist in the namespace ...` in the Editor assembly) and log GUID conflicts

### Removed
- N/A

## [1.1.0] - 2026-12-14

### Added
- **Claude Agent Skill** (`Skills~/unity-skill-system`): teaches AI assistants how to create in-game skills with the package, respect the naming and `Resources` rules, build skill trees, wire `SkillManager` and troubleshoot common problems
  - `SKILL.md`: rules, naming conventions, workflow, quick reference and troubleshooting table
  - `references/api.md`: every type and member, `SkillManager` behaviour and edge cases, editor generators, assembly layout, build stripping, extending without editing the package, testing
  - `references/examples.md`: complete examples (passive perk with an event, unlockable move, skill tree base classes, skill tree service with prerequisites, points and saving, VContainer + SignalBus wiring, bootstrap without DI, diagnostics, tests)
  - `templates/`: starting points for SkillData and Skill classes, a bootstrap `MonoBehaviour` and a VContainer entry point
- README section on using the package with AI assistants (the skill is not part of the `.unitypackage`; copy it from the repository)
- README: install instructions for a specific version tag, naming rules and `TryGetSkill` usage
- `ROADMAP.md` with planned features

### Changed
- N/A

### Fixed
- `SkillManager` could pick an unrelated type with the same `{SkillName}Skill` name (e.g. a `MonoBehaviour` or an abstract class) and fail to create it; only non-abstract classes with a public parameterless constructor implementing `ISkillLogic<T>` are matched now
- README: skill class example did not follow the `{SkillName}Skill` / `{SkillName}Data` naming (`TestSkill : BaseSkill<TestSkillData>`) and had a broken code block
- README: said reflection is only used for skill discovery; `Initialize` and `ChangeState` are also invoked through reflection
- README: assets are loaded from `Resources/SkillSystem`, not from any `Resources` folder
- `.unitypackage`: the Editor and test assembly definitions now reference the Runtime/Editor assemblies shipped in the package (in 1.0.0 they pointed to missing GUIDs, so the Skill Creator window and the tests did not compile)

### Removed
- N/A

## [1.0.0] - 2026-02-05

### Added
- **Skill Creator Editor Window**: Create skills from `Tools → Skill Creator`
- **Automatic Class Generation**: Generate SkillData and Skill logic classes
- **ScriptableObject Creation**: Automatically create skill assets with assigned SkillName
- **SkillManager Runtime System**: Centralized skill management
- **BaseSkill<T>**: Generic base class for implementing skill logic
- **SkillData**: ScriptableObject base class for storing skill data
- **Edit Mode Tests**: Tests for class generation and asset creation
- **Play Mode Tests**: Tests for runtime execution, pooling, and cancellation logic

### Changed
- N/A

### Fixed
- N/A

### Removed
- N/A