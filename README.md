# Chroma-Inversion

![Unity](https://img.shields.io/badge/Unity-6000.4.8f1-black?logo=unity)
![C#](https://img.shields.io/badge/Language-C%23-239120?logo=csharp)
![Render Pipeline](https://img.shields.io/badge/Pipeline-2D%20URP-blue)
![Team](https://img.shields.io/badge/Team-2%20Developers-orange)

A fast-paced **2D polarity-switching space shooter** built in **Unity 6**, inspired by *Chicken Invaders* and dual-polarity arcade shooters. Players toggle between **Blue** and **Red** polarities on the fly to counter enemies, navigate multi-formation waves, charge a mobile **Mega Beam**, and battle a multi-phase rotating Boss.

---

## Gameplay Preview

| Dual-Polarity Combat (Blue Mode & Colored Waves) | Rotating Dual-Hitbox Boss Fight (Red Mode & Barrage) |
| :---: | :---: |
| ![Polarity Combat](Docs/Screenshots/gameplay_polarity.jpg) | ![Boss Fight](Docs/Screenshots/boss_fight.jpg) |

---

## Core Gameplay & Controls

- **Dual-Polarity Combat:** Switch between **Blue** and **Red** polarity (`PlayerColorController` / `ChromaPolarityBase`) to match or counter enemies, meteors, and dual-hitbox boss phases.
- **10-Level Weapon Progression:** Collect upgrades (`BulletUpgrade`) to scale from 1 to 5 spread projectiles with cumulative fire-rate boosts (`PlayerShooting`).
- **Channelled Mega Beam:** Build energy (`PlayerEnergy` + `EnergyOrb`) to unleash a ship-tracking `MegaBeam` while retaining full movement control.
- **Checkpoint Persistence:** Automatic wave progress saving and resume support via `SaveSystem` & `GameSaveData`.

| Input | Action |
| :--- | :--- |
| **Mouse** | Move ship (viewport-clamped smooth follow) |
| **Left Click (Hold)** | Fire primary weapon |
| **Right Click** | Toggle polarity (**Blue ↔ Red**) |
| **Space** | Fire **Mega Beam** (when Energy is full) |
| **Esc** | Pause / Settings menu |

---

## Architecture & Technical Highlights

### 1. Modular Multi-Phase Boss AI (`BossController` + Independent Attack Components)
- **Coroutine Behavior Loop:** `BossController` alternates cleanly between `SpinPhase` (180° rotation flipping the dual Blue/Red `BossHalfHitbox`) and `MovePhase` (repositioning within screen bounds).
- **Event-Driven Enrage:** Subscribes to `BossHealth.OnDamaged` (`OnEnable` / `OnDisable`) to trigger an Enrage phase at `≤ 35% HP`, boosting spin speed and fire rate without polling in `Update`.
- **Component-Based Attack Patterns:** Boss abilities are isolated into 4 independent components for easy tuning and reuse:
  - `BossBeamAttack` — coroutine-driven telegraph warning followed by beam execution.
  - `BossFanShotAttack` — wide spread barrage.
  - `BossTripleShotAttack` — focused 3-shot burst.
  - `BossSummonAttack` — spawns support minions with an active minion cap.

### 2. Interface-Driven Wave Orchestration (`IWaveSpawner` + `WaveSequencer`)
- **Polymorphic Spawners:** `IWaveSpawner` standardizes `StartWave()` and the `OnWaveCleared` event across **5 distinct wave implementations**: `GridWaveSpawner`, `RandomFlutterWaveSpawner`, `ShooterFlutterWaveSpawner`, `MeteorShowerWaveSpawner`, and `BossWaveSpawner`.
- **Sequential Flow & Checkpoints:** `WaveSequencer` drives wave progression in a Coroutine — showing `WaveBannerUI`, waiting via `WaitUntil` for `OnWaveCleared`, unsubscribing listeners to prevent leaks, and saving checkpoint progress through `SaveSystem`.

### 3. Object Pooling & Decoupled Combat (`ObjectPooler` + `IDamageable`)
- **Zero-Spike Bullet Pooling:** `ObjectPooler` maintains a `Dictionary<GameObject, Queue<GameObject>>` per prefab to recycle high-frequency projectiles instead of calling `Instantiate`/`Destroy` every frame, minimizing GC allocations.
- **Interface-Based Damage:** `IDamageable` (`TakeDamage`) decouples `Bullet`, `MegaBeam`, and hazards from concrete targets (`EnemyHealth`, `BossHealth`, `MeteorHealth`), allowing new destructible entities to be added without `if/else` type branching.

```mermaid
flowchart LR
    WS[WaveSequencer] -->|StartWave / OnWaveCleared| IW["IWaveSpawner (5 Wave Types)"]
    WS -->|Save Checkpoint| SS[SaveSystem]

    PS[PlayerShooting] -->|Spawn / Return| OP["ObjectPooler (Dictionary + Queue)"]
    OP --> B[Bullet]
    B -->|TakeDamage| ID[IDamageable]
    ID -.-> EH[EnemyHealth]
    ID -.-> BH[BossHealth]
    ID -.-> MH[MeteorHealth]

    BH -->|OnDamaged -> Enrage <= 35% HP| BC[BossController]
    BC --- BA["4 Attack Components (Beam / Fan / Triple / Summon)"]
```

---

## Project Structure

```text
Assets/
├── Animations/
├── Audio/
├── Prefabs/
├── Scenes/
│   ├── MainMenu.unity          # Entry scene (New Game / Continue / Settings)
│   ├── LoadingScene.unity      # Async transition scene via Loader
│   └── SampleScene.unity       # Main gameplay scene
└── Scripts/
    ├── Boss/                   # BossController, BossHealth, BossHalfHitbox, 4 Attack components
    ├── Core/                   # ObjectPooler, IDamageable, IWaveSpawner, SaveSystem, AudioManager
    ├── Enemy/                  # EnemyController, EnemyHealth, EnemyPolarity, EnemyShooting
    ├── Gameplay/               # WaveSequencer, 5 WaveSpawners, ChromaPolarityBase, PlayerEnergy
    ├── Meteor/                 # MeteorController, MeteorHealth, MeteorPolarity
    ├── Player/                 # PlayerMovement, PlayerShooting, PlayerColorController, PlayerLife/Shield
    ├── PowerUp/                # BulletUpgrade, ShieldPowerUp, LifePickup
    ├── Projectile/             # ProjectileBase, Bullet, EnemyBullet, MegaBeam
    └── UI/                     # MainMenuUI, InGameUI, PauseMenu, SettingsUI, WaveBannerUI, GameEndUI
```

---

## Team & Contributions

Built collaboratively by a team of 2 developers using GitHub Pull Requests:

- **Tran Gia Thinh (`thinh-git`)** — *Gameplay Programmer (55 commits)*
  - Boss AI architecture (`BossController`, `BossHalfHitbox`, Enrage event hook, and 4 modular attack components).
  - Wave orchestration system (`IWaveSpawner`, `WaveSequencer`, and multi-type wave spawners).
  - Core combat architecture (`ObjectPooler`, `IDamageable`, weapon upgrades, Mega Beam, and polarity combat systems).
- **Minh Hy (`hyminh229`)** — *Co-Developer (38 commits)*
  - Core gameplay support, UI/UX flows, save/settings integration, and game polish.

---

## Getting Started

1. Install **Unity 6 (`6000.4.8f1`)** via Unity Hub.
2. Clone the repository:
   ```bash
   git clone https://github.com/hyminh229/Chroma-Inversion.git
   ```
3. Open the project folder in Unity Hub.
4. Open `Assets/Scenes/MainMenu.unity` and press **Play**.
