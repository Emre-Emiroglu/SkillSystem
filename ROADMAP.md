# SkillSystem Roadmap

Planned work after **1.1.0**. Items are grouped by target version; minor versions (1.x) stay
backward compatible, breaking changes wait for 2.0. Order inside a group is the suggested priority.

## 1.2.0 — Diagnostics and safer runtime

- Clear warnings/errors instead of silent no-ops: unknown skill name, missing `{Name}Skill` class, empty or duplicate `SkillName`, calls before `InitializeManager()`.
- Call `Initialize` / `ChangeState` through `ISkillLogic<T>` instead of reflection by method name (no `AmbiguousMatchException` with overloads, exceptions no longer wrapped in `TargetInvocationException`).
- Cache the skill type lookup per name (no repeated assembly scans for missing skills).
- Reset static state on entering Play Mode (safe with domain reload disabled) and add `SkillManager.IsInitialized`.
- Generated skill classes marked with `[Preserve]` so they survive managed code stripping.

## 1.3.0 — State API

- Public `State` on `BaseSkill<T>` and `SkillManager.GetSkillState(name)`.
- `SkillManager.SkillStateChanged` event (name, old state, new state).
- Query helpers: list of loaded skill names, `TryGetSkill<TSkill>(name, out TSkill)`.
- Optional prerequisites on `SkillData` and a helper that recomputes `Locked` / `Unlockable`.
- `InitializeManager(IEnumerable<SkillData>)` overload for Addressables or custom loading (`Resources/SkillSystem` stays the default).

## 1.4.0 — Editor workflow

- Name validation in Skill Creator (valid C# identifier, not ending in "Skill", no existing type or asset) and feedback messages.
- One-click creation: create the asset automatically after Unity recompiles the generated classes.
- Configurable output folders and namespace (today files go to `Assets/SkillSystem/Runtime/`, which a `.unitypackage` install compiles into the package's own assembly).
- Skill tree overview window showing every skill and its state in Play Mode.

## 2.0.0 — Breaking changes (only when needed)

- Optional built-in save/load of skill states.
- Revisit name-based type discovery (e.g. the data asset references its skill type explicitly).

## Ongoing

- Keep the AI agent skill (`Skills~/unity-skill-system`) in sync with every API change.
- Add evaluation prompts for the skill (new perk, skill tree with prerequisites, VContainer wiring, fixing a skill that silently does nothing) and check them on each release.
- Continuous integration running Edit/Play Mode tests (e.g. GameCI).
