# SkillSystem examples

Complete, copy-ready examples (package 1.1.0+). Each skill = `{Name}Data` + `{Name}Skill` + an
asset in `Assets/Resources/SkillSystem/` with `SkillName = "{Name}"`. Each example lists the
**editor steps** that cannot be done from code — always pass these on to the user. UI code uses
TextMeshPro (`TMPro`) and `UnityEngine.UI`; swap in whatever the project uses.

(A "skill" here is an in-game skill of the SkillSystem package, not a Claude Agent Skill.)

## Contents
- [1. Passive perk (MaxHealthUp) with a state-changed event](#1-passive-perk-maxhealthup-with-a-state-changed-event)
- [2. Unlockable move (DoubleJump) read by gameplay code](#2-unlockable-move-doublejump-read-by-gameplay-code)
- [3. Skill tree: shared base classes](#3-skill-tree-shared-base-classes)
- [4. Skill tree service: prerequisites, points, saving](#4-skill-tree-service-prerequisites-points-saving)
- [5. VContainer + SignalBus wiring and a skill tree panel](#5-vcontainer--signalbus-wiring-and-a-skill-tree-panel)
- [6. Bootstrap without DI](#6-bootstrap-without-di)
- [7. Diagnosing a skill that silently does nothing](#7-diagnosing-a-skill-that-silently-does-nothing)
- [8. Tests](#8-tests)

## 1. Passive perk (MaxHealthUp) with a state-changed event

Editor steps:
1. *Tools → Skill Creator*, name `MaxHealthUp`, **Generate Skill Classes**; replace the two
   generated files with the code below.
2. After Unity recompiles: same window, **Create Skill ScriptableObject**; set **Bonus Health**.
3. Add `PlayerHealth` to the player.

`Assets/SkillSystem/Runtime/Data/MaxHealthUpData.cs`
```csharp
using UnityEngine;

namespace SkillSystem.Runtime.Data
{
    [CreateAssetMenu(fileName = "MaxHealthUpData", menuName = "SkillSystem/SkillData/MaxHealthUpData")]
    public sealed class MaxHealthUpData : SkillData
    {
        #region Fields
        [Header("Max Health Up Data Fields")]
        [SerializeField, Min(0)] private int bonusHealth = 20;
        #endregion

        #region Getters
        public int BonusHealth => bonusHealth;
        #endregion
    }
}
```

`Assets/SkillSystem/Runtime/Skills/MaxHealthUpSkill.cs`
```csharp
using System;
using SkillSystem.Runtime.Data;
using SkillSystem.Runtime.Enums;
using UnityEngine.Scripting;

namespace SkillSystem.Runtime.Skills
{
    [Preserve]
    public sealed class MaxHealthUpSkill : BaseSkill<MaxHealthUpData>
    {
        #region Events
        public event Action<SkillState> StateChanged;
        #endregion

        #region Getters
        public SkillState State => SkillState;
        public int BonusHealth => SkillState == SkillState.Unlocked && SkillData != null ? SkillData.BonusHealth : 0;
        #endregion

        #region Core
        public override void Initialize(MaxHealthUpData skillData) => base.Initialize(skillData);
        public override void ChangeState(SkillState newSkillState)
        {
            base.ChangeState(newSkillState);

            StateChanged?.Invoke(newSkillState);
        }
        #endregion
    }
}
```

`Assets/Scripts/Player/PlayerHealth.cs`
```csharp
using SkillSystem.Runtime.Enums;
using SkillSystem.Runtime.Managers;
using SkillSystem.Runtime.Skills;
using UnityEngine;

public sealed class PlayerHealth : MonoBehaviour
{
    #region Constants
    private const string MaxHealthUpSkillName = "MaxHealthUp";
    #endregion

    #region Fields
    [Header("Player Health Fields")]
    [SerializeField, Min(1)] private int baseMaxHealth = 100;

    private MaxHealthUpSkill _maxHealthUpSkill;
    private int _currentHealth;
    #endregion

    #region Getters
    public int MaxHealth => baseMaxHealth + (_maxHealthUpSkill?.BonusHealth ?? 0);
    public int CurrentHealth => _currentHealth;
    #endregion

    #region Core
    private void Start()
    {
        // SkillManager.InitializeManager() + InitializeSkill(...) must have run before (bootstrap, §6).
        if (SkillManager.TryGetSkill(MaxHealthUpSkillName, out _, out object instance))
            _maxHealthUpSkill = instance as MaxHealthUpSkill;
        else
            Debug.LogWarning($"PlayerHealth: skill '{MaxHealthUpSkillName}' not found.");

        if (_maxHealthUpSkill != null)
            _maxHealthUpSkill.StateChanged += OnMaxHealthUpStateChanged;

        _currentHealth = MaxHealth;
    }
    private void OnDestroy()
    {
        if (_maxHealthUpSkill != null)
            _maxHealthUpSkill.StateChanged -= OnMaxHealthUpStateChanged;
    }
    #endregion

    #region Executes
    public void TakeDamage(int amount) => _currentHealth = Mathf.Max(0, _currentHealth - amount);
    #endregion

    #region Receivers
    private void OnMaxHealthUpStateChanged(SkillState state)
    {
        if (state == SkillState.Unlocked)
            _currentHealth += _maxHealthUpSkill.BonusHealth;   // grant the bonus immediately

        _currentHealth = Mathf.Min(_currentHealth, MaxHealth);
    }
    #endregion
}
```

The skill instance is shared and lives until the next `InitializeManager()`; the player
unsubscribes in `OnDestroy` so a destroyed player is not called.

## 2. Unlockable move (DoubleJump) read by gameplay code

Editor steps: generate `DoubleJump`, create the asset, set **Extra Jumps**; add `PlayerJump` to a
player with a `Rigidbody` and call `Jump()` from the project's input code.

```csharp
// Assets/SkillSystem/Runtime/Data/DoubleJumpData.cs
using UnityEngine;

namespace SkillSystem.Runtime.Data
{
    [CreateAssetMenu(fileName = "DoubleJumpData", menuName = "SkillSystem/SkillData/DoubleJumpData")]
    public sealed class DoubleJumpData : SkillData
    {
        #region Fields
        [Header("Double Jump Data Fields")]
        [SerializeField, Min(1)] private int extraJumps = 1;
        [SerializeField, Min(0f)] private float extraJumpForceMultiplier = 0.8f;
        #endregion

        #region Getters
        public int ExtraJumps => extraJumps;
        public float ExtraJumpForceMultiplier => extraJumpForceMultiplier;
        #endregion
    }
}
```

```csharp
// Assets/SkillSystem/Runtime/Skills/DoubleJumpSkill.cs
using SkillSystem.Runtime.Data;
using SkillSystem.Runtime.Enums;
using UnityEngine.Scripting;

namespace SkillSystem.Runtime.Skills
{
    [Preserve]
    public sealed class DoubleJumpSkill : BaseSkill<DoubleJumpData>
    {
        #region Getters
        public SkillState State => SkillState;
        public bool IsUnlocked => SkillState == SkillState.Unlocked;
        public int ExtraJumps => IsUnlocked ? SkillData.ExtraJumps : 0;
        public float ExtraJumpForceMultiplier => SkillData.ExtraJumpForceMultiplier;
        #endregion

        #region Core
        public override void Initialize(DoubleJumpData skillData) => base.Initialize(skillData);
        public override void ChangeState(SkillState newSkillState) => base.ChangeState(newSkillState);
        #endregion
    }
}
```

```csharp
// Assets/Scripts/Player/PlayerJump.cs
using SkillSystem.Runtime.Managers;
using SkillSystem.Runtime.Skills;
using UnityEngine;

[RequireComponent(typeof(Rigidbody))]
public sealed class PlayerJump : MonoBehaviour
{
    #region Fields
    [Header("Player Jump Fields")]
    [SerializeField, Min(0f)] private float jumpForce = 6f;

    private Rigidbody _rigidbody;
    private DoubleJumpSkill _doubleJumpSkill;
    private bool _isGrounded;
    private int _extraJumpsUsed;
    #endregion

    #region Core
    private void Awake() => _rigidbody = GetComponent<Rigidbody>();
    private void Start()
    {
        // Cache the shared instance once; its state can change later (unlocking takes effect immediately).
        if (SkillManager.TryGetSkill("DoubleJump", out _, out object instance))
            _doubleJumpSkill = instance as DoubleJumpSkill;
    }
    private void OnCollisionEnter(Collision collision)
    {
        _isGrounded = true;
        _extraJumpsUsed = 0;
    }
    private void OnCollisionExit(Collision collision) => _isGrounded = false;
    #endregion

    #region Executes
    public void Jump()
    {
        if (_isGrounded)
        {
            ApplyJump(jumpForce);
            return;
        }

        if (_doubleJumpSkill == null || _extraJumpsUsed >= _doubleJumpSkill.ExtraJumps)
            return;

        _extraJumpsUsed++;
        ApplyJump(jumpForce * _doubleJumpSkill.ExtraJumpForceMultiplier);
    }
    private void ApplyJump(float force)
    {
        Vector3 velocity = _rigidbody.linearVelocity;
        velocity.y = force;
        _rigidbody.linearVelocity = velocity;
    }
    #endregion
}
```
(`Rigidbody.linearVelocity` is the Unity 6 name; `velocity` on older versions.)

## 3. Skill tree: shared base classes

Every node of a tree needs the same fields (display name, icon, cost, prerequisites) and the
tree needs to read any skill's state. Put that in **project** base classes, between `SkillData`
/ `BaseSkill<T>` and the generated classes. Place these files next to the generated ones
(`Assets/SkillSystem/Runtime/Tree/`) so they always end up in the same assembly (see
`api.md#file-and-assembly-layout`); with a `.unitypackage` install they may only use Unity and
the package (no VContainer/SignalBus).

```csharp
// Assets/SkillSystem/Runtime/Tree/TreeSkillData.cs
using SkillSystem.Runtime.Data;
using UnityEngine;

namespace Game.Skills
{
    /// <summary>
    /// Fields shared by every skill tree node. Generated {Name}Data classes derive from this instead of SkillData.
    /// </summary>
    public abstract class TreeSkillData : SkillData
    {
        #region Fields
        [Header("Tree Skill Data Fields")]
        [SerializeField] private string displayName;
        [SerializeField, TextArea] private string description;
        [SerializeField] private Sprite icon;
        [SerializeField, Min(0)] private int cost = 1;
        [SerializeField] private TreeSkillData[] prerequisites;
        #endregion

        #region Getters
        public string DisplayName => string.IsNullOrWhiteSpace(displayName) ? SkillName : displayName;
        public string Description => description;
        public Sprite Icon => icon;
        public int Cost => cost;
        public TreeSkillData[] Prerequisites => prerequisites ?? System.Array.Empty<TreeSkillData>();
        #endregion
    }
}
```

```csharp
// Assets/SkillSystem/Runtime/Tree/ITreeSkill.cs
using SkillSystem.Runtime.Enums;

namespace Game.Skills
{
    /// <summary>
    /// Non-generic view of a tree skill, so services can read any skill instance returned by SkillManager.
    /// </summary>
    public interface ITreeSkill
    {
        TreeSkillData TreeData { get; }
        SkillState State { get; }
    }
}
```

```csharp
// Assets/SkillSystem/Runtime/Tree/TreeSkill.cs
using SkillSystem.Runtime.Enums;
using SkillSystem.Runtime.Skills;

namespace Game.Skills
{
    /// <summary>
    /// Base class for skill tree nodes: exposes the protected state and data of BaseSkill.
    /// </summary>
    public abstract class TreeSkill<TSkillData> : BaseSkill<TSkillData>, ITreeSkill where TSkillData : TreeSkillData
    {
        #region Getters
        public TreeSkillData TreeData => SkillData;
        public SkillState State => SkillState;
        public bool IsUnlocked => SkillState == SkillState.Unlocked;
        #endregion
    }
}
```

A node generated as `CriticalStrike`, then changed to use the base classes (only the base types,
the `using Game.Skills;` and the new members are edits to the generated files):

```csharp
// Assets/SkillSystem/Runtime/Data/CriticalStrikeData.cs
using Game.Skills;
using UnityEngine;

namespace SkillSystem.Runtime.Data
{
    [CreateAssetMenu(fileName = "CriticalStrikeData", menuName = "SkillSystem/SkillData/CriticalStrikeData")]
    public sealed class CriticalStrikeData : TreeSkillData
    {
        #region Fields
        [Header("Critical Strike Data Fields")]
        [SerializeField, Range(0f, 1f)] private float critChance = 0.15f;
        [SerializeField, Min(1f)] private float critMultiplier = 2f;
        #endregion

        #region Getters
        public float CritChance => critChance;
        public float CritMultiplier => critMultiplier;
        #endregion
    }
}
```

```csharp
// Assets/SkillSystem/Runtime/Skills/CriticalStrikeSkill.cs
using Game.Skills;
using SkillSystem.Runtime.Data;
using SkillSystem.Runtime.Enums;
using UnityEngine;
using UnityEngine.Scripting;

namespace SkillSystem.Runtime.Skills
{
    [Preserve]
    public sealed class CriticalStrikeSkill : TreeSkill<CriticalStrikeData>
    {
        #region Executes
        /// <summary>
        /// Returns the damage after a critical roll; unchanged while the skill is not unlocked.
        /// </summary>
        public float ApplyTo(float damage) =>
            IsUnlocked && Random.value < SkillData.CritChance ? damage * SkillData.CritMultiplier : damage;
        #endregion

        #region Core
        public override void Initialize(CriticalStrikeData skillData) => base.Initialize(skillData);
        public override void ChangeState(SkillState newSkillState) => base.ChangeState(newSkillState);
        #endregion
    }
}
```

Editor steps: create the assets (*Tools → Skill Creator → Create Skill ScriptableObject*, or
*Assets → Create → SkillSystem → SkillData → …*) in `Assets/Resources/SkillSystem/`, then fill
**Display Name**, **Icon**, **Cost** and drag the prerequisite assets into **Prerequisites**.

## 4. Skill tree service: prerequisites, points, saving

The single place that changes skill states. `Locked`/`Unlockable` are derived from the
prerequisites; only unlocked skills and the remaining points are saved.

```csharp
// Assets/Scripts/Skills/SkillTreeService.cs
using System;
using System.Collections.Generic;
using System.Linq;
using SkillSystem.Runtime.Enums;
using SkillSystem.Runtime.Managers;
using UnityEngine;

namespace Game.Skills
{
    public sealed class SkillTreeService
    {
        #region Constants
        private const string ResourcesSkillDataFolder = "SkillSystem";   // same folder SkillManager loads
        private const string SaveKey = "SkillTree";
        #endregion

        #region ReadonlyFields
        private readonly Dictionary<string, ITreeSkill> _skills = new();
        #endregion

        #region Fields
        private int _points;
        #endregion

        #region Events
        public event Action<string, SkillState> SkillStateChanged;
        public event Action<int> PointsChanged;
        #endregion

        #region Getters
        public int Points => _points;
        public IReadOnlyDictionary<string, ITreeSkill> Skills => _skills;
        #endregion

        #region Core
        /// <summary>
        /// Loads every tree skill, restores the saved progress and recomputes Locked/Unlockable.
        /// Call once per Play session (it re-initializes SkillManager, dropping all skill states).
        /// </summary>
        public void Initialize(int startPoints)
        {
            _skills.Clear();

            SkillManager.InitializeManager();

            foreach (TreeSkillData data in Resources.LoadAll<TreeSkillData>(ResourcesSkillDataFolder))
            {
                if (string.IsNullOrWhiteSpace(data.SkillName) || _skills.ContainsKey(data.SkillName))
                    continue;

                SkillManager.InitializeSkill(data.SkillName);

                if (SkillManager.TryGetSkill(data.SkillName, out _, out object instance) && instance is ITreeSkill skill)
                    _skills[data.SkillName] = skill;
                else
                    Debug.LogWarning($"SkillTree: asset '{data.name}' has no matching '{data.SkillName}Skill' tree skill class.");
            }

            LoadProgress(startPoints);

            RefreshLockStates();

            foreach (KeyValuePair<string, ITreeSkill> pair in _skills)
                SkillStateChanged?.Invoke(pair.Key, pair.Value.State);

            PointsChanged?.Invoke(_points);
        }
        #endregion

        #region Executes
        public SkillState GetState(string skillName) =>
            _skills.TryGetValue(skillName, out ITreeSkill skill) ? skill.State : SkillState.Locked;
        public bool CanUnlock(string skillName) =>
            _skills.TryGetValue(skillName, out ITreeSkill skill) && skill.State == SkillState.Unlockable &&
            _points >= skill.TreeData.Cost;
        public bool TryUnlock(string skillName)
        {
            if (!CanUnlock(skillName))
                return false;

            _points -= _skills[skillName].TreeData.Cost;

            SetState(skillName, SkillState.Unlocked);

            RefreshLockStates();

            SaveProgress();

            PointsChanged?.Invoke(_points);

            return true;
        }
        public void AddPoints(int amount)
        {
            _points = Mathf.Max(0, _points + amount);

            SaveProgress();

            PointsChanged?.Invoke(_points);
        }
        /// <summary>
        /// Refunds every unlocked skill and locks the tree again.
        /// </summary>
        public void ResetTree()
        {
            foreach (KeyValuePair<string, ITreeSkill> pair in _skills.Where(x => x.Value.State == SkillState.Unlocked).ToList())
            {
                _points += pair.Value.TreeData.Cost;

                SetState(pair.Key, SkillState.Locked);
            }

            RefreshLockStates();

            SaveProgress();

            PointsChanged?.Invoke(_points);
        }
        private void RefreshLockStates()
        {
            foreach (KeyValuePair<string, ITreeSkill> pair in _skills.ToList())
            {
                if (pair.Value.State == SkillState.Unlocked)
                    continue;

                bool prerequisitesMet = pair.Value.TreeData.Prerequisites
                    .Where(x => x != null)
                    .All(x => GetState(x.SkillName) == SkillState.Unlocked);

                SkillState newState = prerequisitesMet ? SkillState.Unlockable : SkillState.Locked;

                if (newState != pair.Value.State)
                    SetState(pair.Key, newState);
            }
        }
        private void SetState(string skillName, SkillState newState)
        {
            SkillManager.ChangeSkillState(skillName, newState);

            SkillStateChanged?.Invoke(skillName, newState);
        }
        private void LoadProgress(int startPoints)
        {
            _points = startPoints;

            if (!PlayerPrefs.HasKey(SaveKey))
                return;

            SkillTreeSave save = JsonUtility.FromJson<SkillTreeSave>(PlayerPrefs.GetString(SaveKey));

            if (save == null)
                return;

            _points = save.points;

            foreach (string skillName in save.unlockedSkills.Where(_skills.ContainsKey))
                SkillManager.ChangeSkillState(skillName, SkillState.Unlocked);   // events are raised at the end of Initialize
        }
        private void SaveProgress()
        {
            SkillTreeSave save = new()
            {
                points = _points,
                unlockedSkills = _skills.Where(x => x.Value.State == SkillState.Unlocked).Select(x => x.Key).ToList()
            };

            PlayerPrefs.SetString(SaveKey, JsonUtility.ToJson(save));

            PlayerPrefs.Save();
        }
        #endregion

        #region Nested
        [Serializable]
        private sealed class SkillTreeSave
        {
            public int points;
            public List<string> unlockedSkills = new();
        }
        #endregion
    }
}
```

Notes:
- Skills removed from the project are ignored on load (`Where(_skills.ContainsKey)`); renamed
  skills lose their progress (the save stores `SkillName`s).
- If the project uses the PersistentData package or a currency model, replace `PlayerPrefs` /
  `_points` with those (e.g. `PersistentDataServiceUtilities.Save(key, data)` in a model's
  `SaveData`, or a `CurrencyModel.ChangeCurrencyValue(...)` call instead of `_points -= cost`).
- A `Locked` skill whose prerequisite is reset becomes `Locked` again automatically; an
  `Unlocked` one stays unlocked (decide per game whether to cascade the reset).

## 5. VContainer + SignalBus wiring and a skill tree panel

Matches projects that wire features with VContainer `LifetimeScope`s and send cross-feature
messages with the SignalBus package (e.g. CoreGameTemplate). `DeclareSignal<T>()` below is the
project's `IContainerBuilder` extension (CoreGameTemplate:
`CoreGameTemplate.Runtime.Utilities.Extensions`, which also needs `RegisterSignalBus()` in a
parent scope); use whatever the project already does to declare signals.

```csharp
// Assets/Scripts/Skills/SkillTreeSettings.cs
using UnityEngine;

namespace Game.Skills
{
    [CreateAssetMenu(fileName = "SkillTreeSettings", menuName = "Game/Skill Tree Settings")]
    public sealed class SkillTreeSettings : ScriptableObject
    {
        #region Fields
        [Header("Skill Tree Settings Fields")]
        [SerializeField, Min(0)] private int startPoints = 3;
        #endregion

        #region Getters
        public int StartPoints => startPoints;
        #endregion
    }
}
```

```csharp
// Assets/Scripts/Skills/SkillSignals.cs
using SkillSystem.Runtime.Enums;

namespace Game.Skills
{
    public readonly struct SkillStateChangedSignal
    {
        #region Properities
        public string SkillName { get; }
        public SkillState SkillState { get; }
        #endregion

        #region Constructor
        public SkillStateChangedSignal(string skillName, SkillState skillState)
        {
            SkillName = skillName;
            SkillState = skillState;
        }
        #endregion
    }
    public readonly struct UnlockSkillSignal
    {
        #region Properities
        public string SkillName { get; }
        #endregion

        #region Constructor
        public UnlockSkillSignal(string skillName) => SkillName = skillName;
        #endregion
    }
}
```

```csharp
// Assets/Scripts/Skills/SkillTreeHandler.cs
using System;
using SkillSystem.Runtime.Enums;
using VContainer.Unity;

namespace Game.Skills
{
    /// <summary>
    /// Initializes the skill tree and bridges it to the SignalBus.
    /// </summary>
    public sealed class SkillTreeHandler : IInitializable, IDisposable
    {
        #region ReadonlyFields
        private readonly SkillTreeService _skillTreeService;
        private readonly SkillTreeSettings _skillTreeSettings;
        private readonly SignalBus.Runtime.SignalBus _signalBus;
        #endregion

        #region Constructor
        public SkillTreeHandler(SkillTreeService skillTreeService, SkillTreeSettings skillTreeSettings,
            SignalBus.Runtime.SignalBus signalBus)
        {
            _skillTreeService = skillTreeService;
            _skillTreeSettings = skillTreeSettings;
            _signalBus = signalBus;
        }
        #endregion

        #region Core
        public void Initialize()
        {
            _skillTreeService.SkillStateChanged += OnSkillStateChanged;
            _signalBus.Subscribe<UnlockSkillSignal>(OnUnlockSkillSignal);

            _skillTreeService.Initialize(_skillTreeSettings.StartPoints);
        }
        public void Dispose()
        {
            _skillTreeService.SkillStateChanged -= OnSkillStateChanged;
            _signalBus.Unsubscribe<UnlockSkillSignal>(OnUnlockSkillSignal);
        }
        #endregion

        #region Receivers
        private void OnSkillStateChanged(string skillName, SkillState skillState) =>
            _signalBus.Fire(new SkillStateChangedSignal(skillName, skillState));
        private void OnUnlockSkillSignal(UnlockSkillSignal signal) => _skillTreeService.TryUnlock(signal.SkillName);
        #endregion
    }
}
```

```csharp
// Assets/Scripts/Skills/SkillTreeScope.cs
using CoreGameTemplate.Runtime.Utilities.Extensions;   // project's DeclareSignal extension
using UnityEngine;
using VContainer;
using VContainer.Unity;

namespace Game.Skills
{
    public sealed class SkillTreeScope : LifetimeScope
    {
        #region Fields
        [Header("Skill Tree Scope Fields")]
        [SerializeField] private SkillTreeSettings skillTreeSettings;
        #endregion

        #region Bindings
        protected override void Configure(IContainerBuilder builder)
        {
            builder.RegisterInstance(skillTreeSettings).AsSelf();
            builder.Register<SkillTreeService>(Lifetime.Singleton).AsSelf();

            builder.DeclareSignal<SkillStateChangedSignal>();
            builder.DeclareSignal<UnlockSkillSignal>();

            builder.RegisterEntryPoint<SkillTreeHandler>().AsSelf();

            builder.RegisterComponentInHierarchy<SkillTreePanel>();
        }
        #endregion
    }
}
```

```csharp
// Assets/Scripts/Skills/SkillNodeView.cs
using SkillSystem.Runtime.Enums;
using TMPro;
using UnityEngine;
using UnityEngine.UI;

namespace Game.Skills
{
    /// <summary>
    /// One node of the skill tree UI. Visuals only.
    /// </summary>
    public sealed class SkillNodeView : MonoBehaviour
    {
        #region Fields
        [Header("Skill Node View Fields")]
        [SerializeField] private TreeSkillData skillData;
        [SerializeField] private Button unlockButton;
        [SerializeField] private Image iconImage;
        [SerializeField] private TMP_Text titleText;
        [SerializeField] private TMP_Text costText;
        [SerializeField] private GameObject lockedOverlay;
        [SerializeField] private GameObject unlockedMark;
        #endregion

        #region Getters
        public string SkillName => skillData.SkillName;
        public Button UnlockButton => unlockButton;
        #endregion

        #region Core
        private void Awake()
        {
            iconImage.sprite = skillData.Icon;
            titleText.SetText(skillData.DisplayName);
            costText.SetText(skillData.Cost.ToString());
        }
        #endregion

        #region Executes
        public void Refresh(SkillState state, bool canAfford)
        {
            lockedOverlay.SetActive(state == SkillState.Locked);
            unlockedMark.SetActive(state == SkillState.Unlocked);
            unlockButton.interactable = state == SkillState.Unlockable && canAfford;
        }
        #endregion
    }
}
```

```csharp
// Assets/Scripts/Skills/SkillTreePanel.cs
using System.Collections.Generic;
using TMPro;
using UnityEngine;
using VContainer;

namespace Game.Skills
{
    public sealed class SkillTreePanel : MonoBehaviour
    {
        #region Fields
        [Header("Skill Tree Panel Fields")]
        [SerializeField] private List<SkillNodeView> nodes = new();
        [SerializeField] private TMP_Text pointsText;

        private SkillTreeService _skillTreeService;
        private SignalBus.Runtime.SignalBus _signalBus;
        #endregion

        #region Core
        [Inject]
        public void Construct(SkillTreeService skillTreeService, SignalBus.Runtime.SignalBus signalBus)
        {
            _skillTreeService = skillTreeService;
            _signalBus = signalBus;

            // Subscribed during the container build, before SkillTreeHandler.Initialize() fires the first states.
            _signalBus.Subscribe<SkillStateChangedSignal>(OnSkillStateChangedSignal);
            _skillTreeService.PointsChanged += OnPointsChanged;

            foreach (SkillNodeView node in nodes)
            {
                SkillNodeView target = node;
                target.UnlockButton.onClick.AddListener(() => _signalBus.Fire(new UnlockSkillSignal(target.SkillName)));
            }
        }
        private void OnDestroy()
        {
            if (_signalBus == null)
                return;

            _signalBus.Unsubscribe<SkillStateChangedSignal>(OnSkillStateChangedSignal);
            _skillTreeService.PointsChanged -= OnPointsChanged;

            nodes.ForEach(x => x.UnlockButton.onClick.RemoveAllListeners());
        }
        #endregion

        #region Executes
        private void RefreshAll()
        {
            foreach (SkillNodeView node in nodes)
                node.Refresh(_skillTreeService.GetState(node.SkillName), _skillTreeService.CanUnlock(node.SkillName));
        }
        #endregion

        #region Receivers
        private void OnSkillStateChangedSignal(SkillStateChangedSignal signal) => RefreshAll();
        private void OnPointsChanged(int points)
        {
            pointsText.SetText(points.ToString());

            RefreshAll();
        }
        #endregion
    }
}
```

Editor steps:
1. *Assets → Create → Game → Skill Tree Settings*; set **Start Points**.
2. Add `SkillTreeScope` to a scene object (child scope of the project's root scope that registers
   the `SignalBus`), assign the settings.
3. Build the UI: one `SkillNodeView` per node (assign its `TreeSkillData` asset, button, image,
   texts, overlay objects), a `SkillTreePanel` that lists the nodes and the points text.

If the project uses ModelViewMediatorController, the panel becomes a `View` + `Mediator` (the
mediator subscribes to `SkillStateChangedSignal` in `SetSubscriptions` and fires
`UnlockSkillSignal` from a controller) — the skill side stays the same.

## 6. Bootstrap without DI

```csharp
// Assets/Scripts/Skills/SkillBootstrap.cs
using Game.Skills;
using UnityEngine;

[DefaultExecutionOrder(-100)]
[DisallowMultipleComponent]
public sealed class SkillBootstrap : MonoBehaviour
{
    #region Fields
    [Header("Skill Bootstrap Fields")]
    [SerializeField, Min(0)] private int startPoints = 3;
    #endregion

    #region Getters
    public static SkillTreeService SkillTree { get; private set; }
    #endregion

    #region Core
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
    private static void ResetStatics() => SkillTree = null;   // safe with domain reload disabled
    private void Awake()
    {
        if (SkillTree != null)
        {
            Destroy(gameObject);
            return;
        }

        DontDestroyOnLoad(gameObject);

        SkillTree = new SkillTreeService();
        SkillTree.Initialize(startPoints);
    }
    #endregion
}
```

Editor step: add `SkillBootstrap` to an object in the first scene. Other scripts use
`SkillBootstrap.SkillTree.TryUnlock("CriticalStrike")` (or `SkillManager` directly, §1–§2).
Without the tree service, the minimal bootstrap is `templates/SkillBootstrap.cs.txt`.

## 7. Diagnosing a skill that silently does nothing

The package logs nothing; this helper says which link of name → asset → class is broken.

```csharp
// Assets/Scripts/Skills/SkillDiagnostics.cs
using SkillSystem.Runtime.Data;
using SkillSystem.Runtime.Managers;
using UnityEngine;

public static class SkillDiagnostics
{
    #region Executes
    /// <summary>
    /// Logs why a skill cannot be used. Call after SkillManager.InitializeManager().
    /// </summary>
    public static bool Check(string skillName)
    {
        if (string.IsNullOrWhiteSpace(skillName))
        {
            Debug.LogError("SkillDiagnostics: empty skill name.");
            return false;
        }

        if (SkillManager.TryGetSkill(skillName, out SkillData data, out object instance))
        {
            Debug.Log($"SkillDiagnostics: '{skillName}' OK → {instance.GetType().FullName} with {data.GetType().Name} '{data.name}'.");
            return true;
        }

        if (data == null)
        {
            SkillData[] all = Resources.LoadAll<SkillData>("SkillSystem");
            Debug.LogError($"SkillDiagnostics: no SkillData with SkillName '{skillName}'. InitializeManager() called? " +
                           $"Assets in Resources/SkillSystem: {all.Length} ({string.Join(", ", System.Array.ConvertAll(all, x => $"'{x.SkillName}'"))}).");
            return false;
        }

        Debug.LogError($"SkillDiagnostics: asset '{data.name}' found, but no class '{skillName}Skill' " +
                       "(non-abstract, public parameterless constructor, deriving BaseSkill<T>). " +
                       "Check the class name, compile errors, or [Preserve] in builds.");
        return false;
    }
    #endregion
}
```

## 8. Tests

The generated classes are in `Assembly-CSharp` (UPM install) or `SkillSystem.Runtime`
(`.unitypackage`). Test asmdefs can't reference `Assembly-CSharp`, so for a UPM install add an
asmdef in `Assets/SkillSystem/Runtime/` (e.g. `Game.Skills`, referencing `SkillSystem.Runtime`)
and reference it from the test asmdef together with `SkillSystem.Runtime`,
`UnityEngine.TestRunner`, `UnityEditor.TestRunner` and `nunit.framework.dll`.

```csharp
// Assets/Tests/EditMode/MaxHealthUpSkillTests.cs — unit test, no manager or assets needed
using NUnit.Framework;
using SkillSystem.Runtime.Data;
using SkillSystem.Runtime.Enums;
using SkillSystem.Runtime.Skills;
using UnityEngine;

public sealed class MaxHealthUpSkillTests
{
    #region Fields
    private MaxHealthUpData _data;
    #endregion

    #region Setup
    [SetUp]
    public void SetUp() => _data = ScriptableObject.CreateInstance<MaxHealthUpData>();
    [TearDown]
    public void TearDown() => Object.DestroyImmediate(_data);
    #endregion

    #region Tests
    [Test]
    public void Bonus_Is_Zero_Until_Unlocked()
    {
        MaxHealthUpSkill skill = new();
        skill.Initialize(_data);

        Assert.AreEqual(SkillState.Locked, skill.State);
        Assert.AreEqual(0, skill.BonusHealth);

        skill.ChangeState(SkillState.Unlocked);

        Assert.AreEqual(_data.BonusHealth, skill.BonusHealth);
    }
    [Test]
    public void ChangeState_Raises_StateChanged()
    {
        MaxHealthUpSkill skill = new();
        skill.Initialize(_data);

        SkillState? received = null;
        skill.StateChanged += state => received = state;

        skill.ChangeState(SkillState.Unlockable);

        Assert.AreEqual(SkillState.Unlockable, received);
    }
    #endregion
}
```

```csharp
// Assets/Tests/PlayMode/SkillAssetsTests.cs — every asset in Resources/SkillSystem has a class
using NUnit.Framework;
using SkillSystem.Runtime.Data;
using SkillSystem.Runtime.Enums;
using SkillSystem.Runtime.Managers;
using SkillSystem.Runtime.Skills;
using UnityEngine;

public sealed class SkillAssetsTests
{
    #region Setup
    [SetUp]
    public void SetUp() => SkillManager.InitializeManager();
    #endregion

    #region Tests
    [Test]
    public void Every_SkillData_Has_A_Skill_Class()
    {
        foreach (SkillData data in Resources.LoadAll<SkillData>("SkillSystem"))
        {
            Assert.IsFalse(string.IsNullOrWhiteSpace(data.SkillName), $"Asset '{data.name}' has an empty SkillName.");
            Assert.IsTrue(SkillManager.TryGetSkill(data.SkillName, out _, out object instance),
                $"No '{data.SkillName}Skill' class for asset '{data.name}'.");
            Assert.NotNull(instance);
        }
    }
    [Test]
    public void InitializeManager_Resets_Skill_States()
    {
        SkillManager.InitializeSkill("DoubleJump");
        SkillManager.ChangeSkillState("DoubleJump", SkillState.Unlocked);

        SkillManager.InitializeManager();
        SkillManager.TryGetSkill("DoubleJump", out _, out object instance);

        Assert.AreEqual(SkillState.Locked, ((DoubleJumpSkill)instance).State);
    }
    #endregion
}
```

`SkillTreeService` tests write `PlayerPrefs`; delete the `"SkillTree"` key in `[SetUp]` and
`[TearDown]` (`PlayerPrefs.DeleteKey`) so tests don't read each other's progress.
