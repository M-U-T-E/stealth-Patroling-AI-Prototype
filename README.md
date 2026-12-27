# Stealth Patrolling AI Prototype (Unreal Engine 5)

![Stealth Patrolling AI Showcase](docs/showcase.gif)

*Highlights from `showcase.mp4` (stealth takedown & ragdoll, chase/platform traversal, and AI search debug visualization).*

A Blueprint-only **Unreal Engine 5** stealth patrolling AI prototype built while learning Behavior Trees, Blackboards, AI Perception, EQS (Environment Query System), NavLink Proxy launching, Animation Notifies, and basic stealth takedowns.

> **Project file:** `stealth_AIpatrol_BT.uproject` (configured for `EngineAssociation: "5.9"` — some assets retain UE 5.0/5.3 package versions from when the prototype was originally created, while `Patrolling_AI` and `BP_ThirdPersonCharacter` were re-saved in 5.9).

---

## Table of Contents

- [Overview & Features](#overview--features)
- [Controls](#controls)
- [Repository Structure](#repository-structure)
- [Key Asset Locations](#key-asset-locations)
  - [`Content/` (Root Blueprints & Assets)](#content-root-blueprints--assets)
  - [`Content/NavLinkProxyLaunchingAI/`](#contentnavlinkproxylaunchingai)
  - [`Content/ThirdPerson/AI/`](#contentthirdpersonai)
- [How the AI Works](#how-the-ai-works)
  - [Enums & State Model](#enums--state-model)
  - [Blackboard (`Patroling_AI_BB`)](#blackboard-patroling_ai_bb)
  - [Behavior Tree (`Patrolling_AI_BT`)](#behavior-tree-patrolling_ai_bt)
  - [Perception & Speed Scaling (`Patrolling_AIController`)](#perception--speed-scaling-patrolling_aicontroller)
  - [EQS Patrol Query (`EQ_GetPatrolingLocation`)](#eqs-patrol-query-eq_getpatrolinglocation)
  - [Custom BT Services & Tasks](#custom-bt-services--tasks)
  - [Interfaces & Animation-Driven Behavior](#interfaces--animation-driven-behavior)
  - [NavLink Proxy AI Launching](#navlink-proxy-ai-launching)
  - [Player Stealth Kill & Movement (`BP_ThirdPersonCharacter`)](#player-stealth-kill--movement-bp_thirdpersoncharacter)
- [Level Setup (`ThirdPersonMap`)](#level-setup-thirdpersonmap)
- [Getting Started](#getting-started)
- [Notes & Known Prototype Quirks](#notes--known-prototype-quirks)

---

## Overview & Features

- **State-driven Behavior Tree** switching dynamically between `Patroling`, `Searching`, and `Following` via Blackboard decorators with `FlowAbortMode::Both`.
- **AI Sight Perception** tuned to spot actors tagged `Player` within a focused forward vision cone.
- **EQS-powered patrolling** using a 180° cone generator scored by distance, line-of-sight trace, pathfinding validity, and overlap clearance.
- **Midpoint search pattern** that investigates navigable points biased between the AI and the target's last spotted location before returning to patrol.
- **Close-range dodge reaction** during pursuit (`FollowingState::Dogging away`) with montage rotation driven by an `AnimNotifyState` and air-state cancellation.
- **Stealth takedown system** checking rear/flank angle from the Blackboard, playing paired killer/victim montages, and triggering ragdoll physics via an `AnimNotify`.
- **Smart NavLink Proxy launching** allowing chasing/searching AI to jump/launch across navigation gaps using `LaunchCharacter`.
- **Performance GameInstance** that applies low-scalability console settings on startup for high-FPS testing.

---

## Controls

Defined in `Config/DefaultInput.ini`:

| Action | Key / Input |
| :--- | :--- |
| Move | `W` `A` `S` `D` / Arrow Keys / Left Stick |
| Look | Mouse / Right Stick |
| Jump | `Space` / Gamepad Face Button Bottom |
| Walk Slowly | `Left Alt` |
| Stealth Kill | `E` |

---

## Repository Structure

```text
stealth_AIpatrol/
├── stealth_AIpatrol_BT.uproject
├── Config/                                 # Engine, Game, Input, and Editor configs
│   ├── DefaultEditor.ini
│   ├── DefaultEditorPerProjectUserSettings.ini
│   ├── DefaultEngine.ini                   # Startup map, GameMode, GameInstance, DX12/Lumen settings
│   ├── DefaultGame.ini
│   ├── DefaultInput.ini                    # Custom "Stealth Kill" (E) & "Walk Slowly" (LeftAlt) mappings
│   └── HoloLens/HoloLensEngine.ini
└── Content/
    ├── Custom_GI_BP.uasset                 # Performance console-command GameInstance
    ├── jump_for_sucess_nav_link_proxy_BP.uasset
    ├── killer_Stealthkill4UE4.uasset       # Source stealth-kill animation (attacker)
    ├── map_NQF.uasset                      # NavigationQueryFilter excluding NavArea_Null
    ├── victum_Stealthkill4UE4.uasset       # Source stealth-kill animation (victim)
    ├── NavLinkProxyLaunchingAI/            # Smart NavLink Proxy launcher Blueprint & interface
    ├── ThirdPerson/
    │   ├── AI/                             # Core AI character, controller, enums, interface, component, library
    │   │   ├── anim/                       # Dodge & stealth-kill animations, montages, and AnimNotifies
    │   │   └── BT_Tasks/                   # Behavior Tree, Blackboard, EQS query, tasks, and services
    │   ├── Blueprints/
    │   │   ├── BP_ThirdPersonCharacter.uasset
    │   │   └── BP_ThirdPersonGameMode.uasset
    │   └── Maps/
    │       ├── ThirdPersonMap.umap
    │       └── ThirdPersonMap_BuiltData.uasset
    ├── Characters/Mannequins/              # Default UE5 Manny/Quinn meshes, materials, rigs, animations
    ├── LevelPrototyping/                   # Default UE5 prototype grid meshes & materials
    ├── __ExternalActors__/                 # World Partition external actor files for ThirdPersonMap
    └── __ExternalObjects__/                # World Partition external objects for ThirdPersonMap
```

Generated Unreal folders (`Binaries/`, `DerivedDataCache/`, `Intermediate/`, `Saved/`) and IDE/user folders are excluded via `.gitignore`.

---

## Key Asset Locations

### `Content/` (Root Blueprints & Assets)

| Asset | Parent Class | Purpose |
| :--- | :--- | :--- |
| `Custom_GI_BP.uasset` | `GameInstance` | Set as `GameInstanceClass` in `Config/DefaultEngine.ini`. On `ReceiveInit`, executes console commands to maximize FPS during testing (`t.maxfps 0`, `r.vsync 0`, `r.ScreenPercentage 100`, `r.ViewDistanceScale 0.4`, `r.SkeletalMeshLODBias 1`, `r.PostProcessAAQuality 0`, `r.DetailMode 0`, `sg.TextureQuality 0`, `sg.PostProcessQuality 0`, `sg.ShadowQuality 0`, `sg.EffectsQuality 0`, `FoliageQuality 0`). |
| `jump_for_sucess_nav_link_proxy_BP.uasset` | `TriggerBox` | An earlier jump-trigger experiment (`BoxExtent: 140 × 28.75 × 21.25`, `AreaClass: NavArea_Obstacle`). On actor overlap, casts to `Patrolling_AI`, checks `IsFalling`, triggers `Character.Jump`, and waits with a `0.5s` delay. Not currently placed in `ThirdPersonMap` (superseded by `BP_NavLinkProxy_launch`). |
| `map_NQF.uasset` | `NavigationQueryFilter` | Navigation query filter that explicitly excludes `NavArea_Null` (`bIsExcluded: true`). |
| `killer_Stealthkill4UE4.uasset` | Anim Sequence | Source attacker animation for stealth takedowns (also duplicated under `Content/ThirdPerson/AI/anim/killer_Stealthkill.uasset` for the montage). |
| `victum_Stealthkill4UE4.uasset` | Anim Sequence | Source victim animation for stealth takedowns (also present under `Content/ThirdPerson/AI/anim/victum_Stealthkill4UE4.uasset` for the montage). |

### `Content/NavLinkProxyLaunchingAI/`

| Asset | Parent Class | Purpose |
| :--- | :--- | :--- |
| `BPI_NavLinkReached.uasset` | `Interface` | Defines `NavLinkInRange(Destination)` so a NavLink Proxy can notify an AI pawn to launch toward its link endpoint without hard-coding movement logic inside the proxy. |
| `BP_NavLinkProxy_launch.uasset` | `NavLinkProxy` | Smart-link-enabled NavLink (`bSmartLinkIsRelevant: true`). On `ReceiveSmartLinkReached`, casts the reached actor to `Patrolling_AI`, fetches and casts its controller to `Patrolling_AIController`, checks AI status (`Searching` / `Following`), and sends the `BPI_NavLinkReached.NavLinkInRange` interface message. |

### `Content/ThirdPerson/AI/`

#### Core AI Assets

| Asset | Parent Class | Purpose |
| :--- | :--- | :--- |
| `AIStatus.uasset` | `UserDefinedEnum` | High-level AI state enum: `Nothing`, `Patroling`, `Searching`, `Following`, `Died`. |
| `FollowingState.uasset` | `UserDefinedEnum` | Sub-state enum used while `AIStatus == Following`: `Normal Follow`, `Dogging away`. |
| `AI_Interface.uasset` | `Interface` | Communication contract for stealth, dodge, and rotation: `Can Stealth?`, `Execute Stealth`, `Stealth Ragdoll`, `Dodge Away`, `cancel Dodge Away while Falling`, `Change Rotation`. |
| `AI_PatrolingComponent.uasset` | `ActorComponent` | Waypoint-based patrol helper holding `PatrolingPoints`, `Current Point`, `Local Point`, and `Flipped Path` with a `Find Next Point` function. Kept from an earlier patrol iteration (replaced by EQS patrolling in the active Behavior Tree). |
| `General_Library.uasset` | `BlueprintFunctionLibrary` | Reusable helper functions: `Get The Distance` (`VSize`), `Get The Angle` (`NormalizedDeltaRotator` between look-at rotation and actor rotation), and `Get midpoint by Alpha` (`VLerp`). |
| `Patrolling_AI.uasset` | `Character` | The AI guard pawn (`SKM_Manny` + `ABP_Manny`). Uses `Patrolling_AIController`, owns `AI_PatrolingComponent`, and implements both `AI_Interface` and `BPI_NavLinkReached`. Handles stealth victim montage playback, ragdoll physics on death, dodge montage playback, smooth `RInterpTo` rotation during montages, cancelling dodge while falling, and `LaunchCharacter` traversal for NavLinks. |
| `Patrolling_AIController.uasset` | `AIController` | Owns the `AIPerception` component (`AISense_Sight`), initializes `Patroling_AI_BB` and runs `Patrolling_AI_BT` on `ReceiveBeginPlay`, updates Blackboard keys on perception events, and scales `CharacterMovement.MaxWalkSpeed` in `set speed by Status`. |

#### `Content/ThirdPerson/AI/BT_Tasks/`

| Asset | Type | Purpose |
| :--- | :--- | :--- |
| `Patroling_AI_BB.uasset` | `BlackboardData` | Stores all shared runtime AI state keys (listed below). |
| `Patrolling_AI_BT.uasset` | `BehaviorTree` | Main AI decision tree driving Following, Searching, and Patroling. |
| `EQ_GetPatrolingLocation.uasset` | `EnvQuery` | Cone-based EQS query used to pick patrol destinations. |
| `eqs_testpawn.uasset` | `EQSTestingPawn` | Editor helper pawn placed in `ThirdPersonMap` to visualize and debug EQS scoring. |
| `Calculate_DistanceAndAngle.uasset` | `BTService` | Runs every `0.02s` to update `Distance`, `Angle`, `Can Stealth?`, and `Follow State`. |
| `Cancel_DodgeAnim_While_Falling.uasset` | `BTService` | Runs every `0.2s` during the `Following` branch to stop `Dodge_anim_Montage_root` if the AI starts falling. |
| `Dodge_away.uasset` | `BTTask` | Calls `AI_Interface.Dodge Away` on the controlled AI pawn (passing `Focused Actor`). |
| `FindRandomLocation.uasset` | `BTTask` | Picks a navigable search point around an interpolated midpoint between the AI and `Last Spoted Location`, draws debug capsules/lines, and increments `SearchingIndex`. |
| `CheckForSearchingIndex.uasset` | `BTTask` | Checks whether `SearchingIndex < 3`; once search attempts are exhausted, resets `SearchingIndex` to `0`, switches `AIStatus` back to `Patroling`, and restores `MaxWalkSpeed` to `300`. |
| `FindNextPatrolingLocation.uasset` | `BTTask` | Legacy waypoint task calling `AI_PatrolingComponent.Find Next Point` and projecting to navigation. Still referenced in the BT package's export list, but superseded by `BTTask_RunEQSQuery` in the active tree. |

#### `Content/ThirdPerson/AI/anim/`

| Asset | Type | Purpose |
| :--- | :--- | :--- |
| `Dodge_anim.uasset` / `Dodge_anim_Montage_root.uasset` | Anim / Montage | Root-motion dodge montage (`1.63s`, `DefaultSlot`). Uses `Rotate_while_Playing_anim` notify state. |
| `killer_Stealthkill.uasset` / `killer_Stealthkill_Montage.uasset` | Anim / Montage | Attacker stealth-kill montage (`6.3s`, `DefaultSlot`, `BlendOut: 0.0`). |
| `victum_Stealthkill4UE4.uasset` / `victum_Stealthkill4UE4_Montage.uasset` | Anim / Montage | Victim stealth-kill montage (`6.3s`, `DefaultSlot`). Triggers `StealthRagdollAN`. |
| `Rotate_while_Playing_anim.uasset` | `AnimNotifyState` | Calls `AI_Interface.Change Rotation` on `Received_NotifyBegin` and `Received_NotifyEnd` (`Rotate: true`, `Max Rotation: 100`, `Max Rotation Per Sec: 1000`). |
| `StealthRagdollAN.uasset` | `AnimNotify` | Calls `AI_Interface.Stealth Ragdoll` on the mesh owner during the victim stealth-kill montage to disable movement and simulate ragdoll physics. |

---

## How the AI Works

### Enums & State Model

- **`AIStatus`**
  - `NewEnumerator0` — `Nothing`
  - `NewEnumerator1` — `Patroling`
  - `NewEnumerator2` — `Searching`
  - `NewEnumerator3` — `Following`
  - `NewEnumerator4` — `Died`
- **`FollowingState`**
  - `NewEnumerator0` — `Normal Follow`
  - `NewEnumerator1` — `Dogging away`

### Blackboard (`Patroling_AI_BB`)

| Key Name | Type | Purpose |
| :--- | :--- | :--- |
| `SelfActor` | `Object (Actor)` | Reference to the controlled `Patrolling_AI` pawn. |
| `AIStatus` | `Enum (AIStatus)` | Active high-level behavior branch (`Patroling`, `Searching`, `Following`, etc.). |
| `Focused Actor` | `Object (Actor)` | Currently spotted/tracked target (actor tagged `Player`). |
| `Point Location` | `Vector` | Destination coordinate written by EQS or `FindRandomLocation` for `MoveTo`. |
| `Last Spoted Location` | `Vector` | Last known position of the player, written when sight is lost/updated. |
| `SearchingIndex` | `Int` | Counter tracking how many search points have been visited before returning to patrol. |
| `Follow State` | `Enum (FollowingState)` | Sub-state inside `Following` (`Normal Follow` vs. `Dogging away`). |
| `Angle` | `Float` | Absolute yaw angle (degrees) from the AI's facing direction toward `Focused Actor`. |
| `Distance` | `Float` | Distance (uu) between the AI and `Focused Actor`. |
| `Can Stealth?` | `Bool` | True when the player is within the rear/flank stealth angle arc (`82.5°`–`180°`). |

### Behavior Tree (`Patrolling_AI_BT`)

All Blackboard decorators use **`FlowAbortMode::Both`** so state changes immediately preempt active branches (e.g., spotting the player immediately interrupts patrolling or searching).

```mermaid
flowchart TD
    Root["Root"] --> Outer["Selector (Outer)"]
    Outer --> Main["Selector<br/>Service: Calculate_DistanceAndAngle (0.02s)"]

    Main -->|"AIStatus == Following<br/>(Abort: Both)"| FollowSel["Selector<br/>Service: Cancel_DodgeAnim_While_Falling (0.2s)"]
    FollowSel -->|"Follow State == Normal Follow<br/>(Abort: Both)"| MoveFollow["MoveTo Focused Actor<br/>(AcceptableRadius: 70)"]
    FollowSel -->|"Follow State == Dogging away<br/>(Abort: Both)"| Dodge["Task: Dodge_away"]

    Main -->|"AIStatus == Searching<br/>(Abort: Both)"| SearchSeq["Sequence"]
    SearchSeq --> FindRand["Task: FindRandomLocation"]
    FindRand --> MoveSearch["MoveTo Point Location"]
    MoveSearch --> WaitSearch["Wait 2.0s"]
    WaitSearch --> CheckIdx["Task: CheckForSearchingIndex"]

    Main -->|"AIStatus == Patroling<br/>(Abort: Both)"| PatrolSeq["Sequence"]
    PatrolSeq --> RunEQS["Run EQS: EQ_GetPatrolingLocation<br/>-> Point Location"]
    RunEQS --> MovePatrol["MoveTo Point Location<br/>(AcceptableRadius: 8, TimeLimit: 10s)"]
    MovePatrol --> WaitPatrol["Wait 1.5s"]
```

### Perception & Speed Scaling (`Patrolling_AIController`)

- **Sight configuration (`AISenseConfig_Sight`):**
  - `SightRadius`: `950` uu
  - `LoseSightRadius`: `1350` uu
  - `PeripheralVisionAngleDegrees`: `32.5°` half-angle (`65°` total vision cone)
  - `PointOfViewBackwardOffset`: `200` uu
  - `NearClippingRadius`: `200` uu
  - Detects neutrals and friendlies, then filters specifically with `ActorHasTag("Player")`.
- **Perception handling (`OnTargetPerceptionUpdated`):**
  - Stores `Spotted Actor` and `Stimulus`, checks `ActorHasTag("Player")`, and updates `Focused Actor`, `Last Spoted Location`, `SearchingIndex`, `AIStatus`, and `Follow State` on the Blackboard.
  - Default `losing range` variable: `800` uu.
- **Walk speed scaling (`set speed by Status`):**
  - The controller scales `CharacterMovement.MaxWalkSpeed` across three values based on AI state: `300`, `450`, and `600` (with `CheckForSearchingIndex` explicitly resetting `MaxWalkSpeed` to `300` when transitioning back to `Patroling`).

### EQS Patrol Query (`EQ_GetPatrolingLocation`)

Uses a single `EnvQueryGenerator_Cone` option:

- `ConeDegrees`: `180`
- `Range`: `2000` uu
- `AlignedPointsDistance`: `120` uu

All four tests use `TestPurpose: Score`:

| Order | Test | Details | Weight / ScoringFactor |
| :---: | :--- | :--- | :--- |
| 0 | `EnvQueryTest_Distance` | `FilterType: Minimum` | `ScoringFactor: 0.3941` (`TestWeightPct: 0.7487`) |
| 1 | `EnvQueryTest_Trace` | Channel `ECC_Camera` (`TraceTypeQuery2`) | `ScoringFactor: 0.5264` (`TestWeightPct: 1.0`) |
| 2 | `EnvQueryTest_Pathfinding` | Navigable path check | `ScoringFactor: 0.3877` (`TestWeightPct: 0.7364`) |
| 3 | `EnvQueryTest_Overlap` | Box extent `60 × 60 × 60`, `BoolValue: false` | `ScoringFactor: 0.3` (`TestWeightPct: 0.5699`) |

### Custom BT Services & Tasks

1. **`Calculate_DistanceAndAngle` (Service, every `0.02s`)**
   - Reads `Focused Actor`, computes distance (`General_Library.Get The Distance`) and rotation delta (`General_Library.Get The Angle`), and writes `Distance` and `Abs(Angle.Yaw)` to the Blackboard.
   - Evaluates `InRange_FloatFloat(Abs(Angle.Yaw), 82.5, 180.0)` to update `Can Stealth?` (true when the player approaches from the flank/rear outside the AI's forward cone).
   - While `AIStatus == Following`, checks `Distance` against `100.0` uu to toggle `Follow State` between `Normal Follow` and `Dogging away`.
2. **`Cancel_DodgeAnim_While_Falling` (Service, every `0.2s`)**
   - Reads `SelfActor`, casts to `Patrolling_AI`, checks `NavMovementComponent.IsFalling()`, and calls `StopAnimMontage` (`Dodge_anim_Montage_root`) if the AI leaves the ground mid-dodge.
3. **`Dodge_away` (Task)**
   - Reads `Focused Actor` and invokes `AI_Interface.Dodge Away` on the AI pawn, triggering `Dodge_anim_Montage_root`.
4. **`FindRandomLocation` (Task)**
   - Computes an interpolated midpoint between the AI and `Last Spoted Location` using `General_Library.Get midpoint by Alpha` with a random alpha in `[0.5, 0.85]`.
   - Calls `K2_GetRandomLocationInNavigableRadius` with radius `250.0` uu and writes the result to `Point Location`.
   - Increments `SearchingIndex` and draws debug capsules/lines (`DrawDebugCapsule` / `DrawDebugLine`) for visualization (plus a leftover debug `PrintString`).
5. **`CheckForSearchingIndex` (Task)**
   - Checks `SearchingIndex < 3`. Once the AI finishes its search attempts, resets `SearchingIndex` to `0`, sets `AIStatus` back to `Patroling`, and sets `CharacterMovement.MaxWalkSpeed` to `300.0`.

### Interfaces & Animation-Driven Behavior

- **`AI_Interface`** decouples BT tasks, the player, and AnimNotifies from `Patrolling_AI`:
  - `Can Stealth?` — checked before allowing a takedown.
  - `Execute Stealth` — triggers `victum_Stealthkill4UE4_Montage` on the AI.
  - `Stealth Ragdoll` — fired by `StealthRagdollAN` inside the victim montage to disable movement, adjust collision, and enable physics simulation (`SetSimulatePhysics` + `SetPhysicsLinearVelocity`).
  - `Dodge Away` — triggers `Dodge_anim_Montage_root`.
  - `cancel Dodge Away while Falling` — stops the dodge montage when airborne.
  - `Change Rotation` — toggled by `Rotate_while_Playing_anim` (`Received_NotifyBegin` / `Received_NotifyEnd`) to drive smooth `RInterpTo` facing updates during the dodge montage.
- **`BPI_NavLinkReached`** decouples `BP_NavLinkProxy_launch` from the AI pawn's jump math (`NavLinkInRange`).

### NavLink Proxy AI Launching

`ThirdPersonMap` places 7 instances of `BP_NavLinkProxy_launch`. When an AI agent traverses a smart link while in `Searching` or `Following`, `BP_NavLinkProxy_launch` sends `BPI_NavLinkReached.NavLinkInRange(Destination)` to `Patrolling_AI`, which computes a launch velocity (using `JumpDuration`) and calls `LaunchCharacter` to arc across the gap or onto an elevated platform.

### Player Stealth Kill & Movement (`BP_ThirdPersonCharacter`)

- Built from the UE5 Third Person template using `SKM_Manny_Simple` and `ABP_Manny`, tagged `Player` so `Patrolling_AIController` sight perception recognizes it.
- **Stealth Kill (`E`):** Calls `AttemptStealth`, traces for a target, queries `AI_Interface.Can Stealth?`, positions/rotates the player relative to the victim, triggers `AI_Interface.Execute Stealth` alongside `killer_Stealthkill_Montage` (`6.3s`), and uses `SetGlobalTimeDilation` with a `Reset Stealth Handle` timer.
- **Walk Slowly (`Left Alt`):** Uses the `smooth decrease speed` Timeline to transition `CharacterMovement.MaxWalkSpeed` smoothly when sneaking.

---

## Level Setup (`ThirdPersonMap`)

`Config/DefaultEngine.ini` opens `Content/ThirdPerson/Maps/ThirdPersonMap.umap` with `BP_ThirdPersonGameMode` and `Custom_GI_BP`. World Partition external actors (`Content/__ExternalActors__/ThirdPerson/Maps/ThirdPersonMap/`) include:

- **4×** `Patrolling_AI` guards
- **7×** `BP_NavLinkProxy_launch` smart links
- **1×** `eqs_testpawn` (EQS visualization helper)
- **1×** `NavMeshBoundsVolume`
- **1×** `PlayerStart`

---

## Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/M-U-T-E/stealth-Patroling-AI-Prototype.git
   ```
2. Open `stealth_AIpatrol_BT.uproject` with **Unreal Engine 5.9** (or the matching UE5 version; note that most assets are UE 5.0/5.3 while `Patrolling_AI` and `BP_ThirdPersonCharacter` were saved in UE 5.9, so opening in an older UE5 version will not load those two Blueprints).
3. Wait for shader compilation / Derived Data Cache generation on first launch.
4. `ThirdPersonMap` opens automatically — press **Play (PIE)** to test patrolling, line-of-sight detection, searching, close-range dodging, NavLink launching, and stealth takedowns (`E` behind a guard).
5. To inspect the AI visually while playing, press `'` (apostrophe) to open the **AI Gameplay Debugger** (NumPad `1`–`5` toggles AI, Behavior Tree, EQS, and Perception overlays).

---

## Notes & Known Prototype Quirks

- This is an archived **learning prototype** rather than a production AI framework, so a few experimental artifacts remain in the project:
  - `FindNextPatrolingLocation` and `AI_PatrolingComponent` are kept from an earlier waypoint-based patrol pass before switching to `EQ_GetPatrolingLocation`.
  - `jump_for_sucess_nav_link_proxy_BP` is an earlier `TriggerBox` jump test kept alongside `BP_NavLinkProxy_launch`.
  - `FindRandomLocation` retains debug capsules/lines and a `PrintString` node for visualizing search sampling.
  - Some original asset names intentionally contain prototype typos (`Patroling_AI_BB`, `Dogging away`, `victum_Stealthkill4UE4`, `Last Spoted Location`, `jump_for_sucess_nav_link_proxy_BP`).
- `Content/Characters/Mannequins/` accounts for ~385 MB of the ~396 MB `Content/` folder (standard UE5 Third Person template assets; every individual file is under 35 MB). If you plan to actively iterate on this repo with heavy binary asset edits, consider tracking `*.uasset` and `*.umap` with [Git LFS](https://git-lfs.com/).
