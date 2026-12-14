# SkillSystem
SkillSystem is a lightweight, modular and editor-friendly skill framework for Unity.
It allows developers to quickly create skill data (ScriptableObjects), generate skill logic classes, and control skill state changes at runtime through a clean and extensible architecture.

## Features
SkillSystem offers the following capabilities:

### Automatic Class Generation
* Generate SkillData classes (ScriptableObjects)
* Generate corresponding Skill logic classes
* Create Skill ScriptableObject instances directly from the editor
* Automatically assign the SkillName field

### Editor Window Tools
* “Skill Creator” editor window for creating skills with one click
* Simple and predictable editor workflow

### Runtime Skill Manager
* Loads all SkillData assets automatically from `Resources/SkillSystem`
* Dynamically creates one skill logic instance per skill at runtime
* Initializes skills on demand
* Changes skill states (`Locked`, `Unlockable`, `Unlocked`) through a centralized manager
* Skill classes are found by name (`{SkillName}Skill`) and called through reflection

### Fully Testable Architecture
* Edit Mode tests for class & asset generation
* Play Mode tests for runtime initialize and change state logic

### AI Agent Skill
* A Claude skill (`Skills~/unity-skill-system`) that teaches AI coding assistants how to create and manage in-game skills with the package (see [Using with AI assistants](#using-with-ai-assistants-claude-skill))

## Getting Started
Install via UPM with git URL

`https://github.com/Emre-Emiroglu/SkillSystem.git`

To install a specific version, append its tag, e.g. `https://github.com/Emre-Emiroglu/SkillSystem.git#SkillSystem-1.1.0`.

Clone the repository
```bash
git clone https://github.com/Emre-Emiroglu/SkillSystem.git
```
This project is developed using Unity version 6000.2.6f2.

## Usage
### 1. Creating Skills from the Editor
Open the skill creation window: **Tools → Skill Creator**

From this window you can:
* Generate **SkillData** class
* Generate **Skill logic** class
* Create the **Skill ScriptableObject**
* Automatically assign the **SkillName** field

For a skill named `DoubleJump` this creates `DoubleJumpData` (in `Assets/SkillSystem/Runtime/Data/`), `DoubleJumpSkill`
(in `Assets/SkillSystem/Runtime/Skills/`) and `Assets/Resources/SkillSystem/DoubleJumpData.asset` with `SkillName = "DoubleJump"`.
These three names must match: `SkillManager` loads the assets from `Resources/SkillSystem` and looks for a class named
`{SkillName}Skill`. Press **Create Skill ScriptableObject** after Unity has compiled the generated classes.

### 2. Writing Skill Logic
An example auto-generated skill class (skill name `DoubleJump`):

```csharp
using SkillSystem.Runtime.Data;
using SkillSystem.Runtime.Enums;

namespace SkillSystem.Runtime.Skills
{
    public sealed class DoubleJumpSkill : BaseSkill<DoubleJumpData>
    {
        public override void Initialize(DoubleJumpData skillData)
        {
            base.Initialize(skillData);

            // TODO: DoubleJumpSkill initialize logic here
        }

        public override void ChangeState(SkillState newSkillState)
        {
            base.ChangeState(newSkillState);

            // TODO: DoubleJumpSkill change state logic here
        }
    }
}
```

### 3. Using SkillManager at Runtime
#### Initialize the SkillManager
Call this once (e.g., in a GameManager):

```csharp
SkillManager.InitializeManager();
```

#### Initialize a Skill
Creates and initializes the skill instance if needed:

```csharp
SkillManager.InitializeSkill("DoubleJump");
```

#### Change Skill State
Updates the runtime state of a skill:

```csharp
SkillManager.ChangeSkillState("DoubleJump", SkillState.Unlocked);
```

#### Access a Skill
Returns the skill's data asset and its runtime instance (created on first access):

```csharp
if (SkillManager.TryGetSkill("DoubleJump", out SkillData data, out object instance) && instance is DoubleJumpSkill doubleJump)
{
    // use your own public members of DoubleJumpSkill
}
```

## Using with AI assistants (Claude Skill)
The package ships an [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) in
`Skills~/unity-skill-system/` that teaches AI coding assistants (Claude Code, Claude.ai, etc.) how to create in-game skills
with this package, respect its naming and `Resources` rules, build skill trees (prerequisites, unlock costs, saving),
wire `SkillManager` (VContainer, SignalBus or a bootstrap `MonoBehaviour`) and troubleshoot common problems.
(A *Claude Agent Skill* is an instruction package for the AI assistant; it is unrelated to the in-game skills this package manages.
The `~` suffix makes Unity ignore the folder, so it adds nothing to your project build.)

The skill contains:
- `SKILL.md` – rules, naming conventions, workflow, quick reference and troubleshooting
- `references/api.md` – every type and member, `SkillManager` behaviour and edge cases, editor generators, assembly layout, build stripping
- `references/examples.md` – complete examples (passive perk, unlockable move, skill tree with prerequisites, points and saving, VContainer + SignalBus, bootstrap without DI, diagnostics, tests)
- `templates/` – starting points for SkillData and Skill classes, a bootstrap `MonoBehaviour` and a VContainer entry point

**Claude Code** – copy the folder into your Unity project's skills directory:

```bash
mkdir -p .claude/skills && cp -r Packages/com.emreemiroglu.skillsystem/Skills~/unity-skill-system .claude/skills/
```

If the package was installed via git URL, it lives in `Library/PackageCache/com.emreemiroglu.skillsystem@<hash>/` instead;
or clone this repository and copy the folder from there. Use `~/.claude/skills/` to make it available in all projects.

> **Installed from a `.unitypackage`?** The skill is not included there: Unity does not import or export folders ending
> with `~`. Copy `Skills~/unity-skill-system` from this repository instead.

**Claude.ai / Claude Desktop** – zip the `unity-skill-system` folder and upload it under *Settings → Capabilities → Skills*.

Then just ask, e.g. *"Add a DoubleJump skill that unlocks an extra jump"*, *"Create a +20 max health perk"*,
*"Build a skill tree with prerequisites and skill points that is saved between sessions"* or
*"Why does TryGetSkill return false for my Dash skill?"*.

## Roadmap
Planned features for upcoming versions are listed in [ROADMAP.md](ROADMAP.md).

## Acknowledgments
Special thanks to the Unity community for their invaluable resources and tools.

For more information, visit the GitHub repository.
