# Current AI Map

This note records the Phase 0 baseline for adding a deterministic tactical commander to the existing OpenRA bot architecture. It is scoped to Command & Conquer: Red Alert first, while noting common code that also serves Tiberian Dawn, Dune 2000, and Tiberian Sun.

## Build Baseline

- macOS 26 on arm64 was validated with the .NET 9 SDK installed under `/usr/local/share/dotnet`.
- `make DOTNET=/usr/local/share/dotnet/dotnet` builds Release successfully.
- `make tests DOTNET=/usr/local/share/dotnet/dotnet` passes the NUnit suite.
- Red Alert content exists locally under `~/Library/Application Support/OpenRA/Content/ra/v2`.
- `./utility.sh ra --check-yaml` and `./utility.sh ra-content --check-yaml` validate the Red Alert rules and content-manager YAML.

## ModularBot Activation

`OpenRA.Mods.Common/Traits/Player/ModularBot.cs` defines `ModularBotInfo` as the selectable bot trait and `ModularBot` as the runtime coordinator.

Activation flow:

1. `OpenRA.Game/Player.cs` identifies bot players from the lobby/session `BotType`.
2. On host only, it selects the player actor trait implementing `IBot` whose `IBotInfo.Type` matches the requested bot type.
3. `ModularBot.Activate(Player p)` is called.
4. Activation is skipped during replay playback via `p.World.IsReplay`.
5. The module caches enabled player-actor traits implementing `IBotTick` and `IBotRespondToAttack`.
6. It calls `BotEnabled(this)` on all `IBotEnabled` traits.

This is the correct entry point for a future `TacticalCommanderBotModule`: implement `IBotEnabled` to create per-player tactical state, `IBotTick` for scheduled thinking, and `IBotRespondToAttack` for defensive events.

## Order Flow

Bot modules do not directly mutate the world. They call `IBot.QueueOrder(Order order)`.

`ModularBot` stores these in a per-bot `Queue<Order>` and issues only a bounded portion each tick:

- `MinOrderQuotientPerTick` controls how quickly queued orders drain.
- Orders are emitted via `world.IssueOrder(orders.Dequeue())`.
- `World.IssueOrder` forwards to `OrderManager.IssueOrder`.
- Non-immediate orders are recorded through normal order flow and replay machinery.

This is the required path for Tactical AI. New tactical behavior must keep issuing ordinary OpenRA orders such as `Move`, `AttackMove`, `Attack`, `Stop`, `ReturnToBase`, `StartProduction`, or support-power order keys.

## Determinism And Replay Constraints

Important constraints already visible in the bot system:

- Bot logic is skipped during replays.
- Bot modules are run inside `Sync.RunUnsynced(Game.Settings.Debug.SyncCheckBotModuleCode, world, ...)`.
- Bot decisions must still be deterministic on the host because their resulting orders are recorded and distributed.
- Existing modules use `world.LocalRandom` for bot-side variation.
- Save/load state is handled by `IGameSaveTraitData` in stateful modules such as `SquadManagerBotModule`, `BaseBuilderBotModule`, `UnitBuilderBotModule`, and `SupportPowerBotModule`.
- Bot code should avoid wall-clock time, live external model calls, unordered tie-breaking, and shared mutable static state.

Future Tactical AI state should be per player, deterministic, and either serialized through `IGameSaveTraitData` or explicitly reset safely after load.

## SquadManager Behavior

`OpenRA.Mods.Common/Traits/BotModules/SquadManagerBotModule.cs` is the current combat coordinator.

Key behavior:

- It tracks `activeUnits`, `unitsHangingAroundTheBase`, and active `Squad` instances.
- `FindNewUnits` scans player-owned actors with `IPositionable`.
- Units listed in `ExcludeFromSquadsTypes` are ignored.
- Units listed in `AirUnitsTypes` are assigned to one Air squad.
- Units listed in `NavalUnitsTypes` are assigned to one Naval squad.
- All other eligible units are added to `unitsHangingAroundTheBase`.
- `CreateAttackForce` creates one Assault squad when idle base units reach `SquadSize + random bonus`.
- The assault uses all current `unitsHangingAroundTheBase`; the code comment explicitly says it does not leave defenders behind.
- `TryToRushAttack` may redirect all squads and idle base units toward an enemy construction yard area when fuzzy strength checks pass.
- `ProtectOwn` creates or reuses one Protection squad when protected actor types are attacked.

The squad state machine lives in `OpenRA.Mods.Common/Traits/BotModules/Squads`.

Ground squad states:

- `GroundUnitsIdleState` picks a visible/reachable enemy and queues grouped `AttackMove`.
- `GroundUnitsAttackMoveState` regroups around a leader, scans for nearby targets, and queues grouped `AttackMove`.
- `GroundUnitsAttackState` queues per-unit `AttackMove` against the current target.
- `GroundUnitsFleeState` sends units to a random own building, then unregisters the squad.

Air squad states:

- `AirIdleState` scans shuffled map chunks for targets judged safe enough relative to anti-air.
- `AirAttackState` issues `Attack` or `ReturnToBase` when ammo is depleted.
- `AirFleeState` sends aircraft home or toward own buildings.

Protection states:

- `UnitsForProtectionAttackState` keeps issuing grouped `AttackMove` toward the threat and backs off once the target is no longer visible.

Baseline weakness: current ground behavior is threshold-driven and squad-count driven rather than mission-driven. It forms large blobs, has limited role separation, limited scout-before-commit logic, weak reserve logic, and no explicit staging, objective scoring, or retreat/refit mission lifecycle.

## Production And Economy Modules

`BaseBuilderBotModule` controls base construction, rally points, refinery placement requests, power margin, production buildings, tech, defenses, and redundant refinery selling. It also responds to attacks by updating `IBotPositionsUpdated.UpdatedDefenseCenter`.

`UnitBuilderBotModule` controls unit production from YAML weights:

- It respects cash threshold and pause requests.
- It can accept explicit production requests through `IBotRequestUnitProduction`.
- `BaseBuilderBotModule` now accepts explicit structure requests through
  `IBotRequestBuildingProduction`, while preserving normal cash, delay, limit,
  power, water, and placement checks.
- It otherwise chooses buildable units by comparing current composition to `UnitsToBuild` shares.
- It receives idle-base-unit counts through `IBotNotifyIdleBaseUnits`.

`HarvesterBotModule` manages idle and inefficient harvesters and requests replacement harvesters through `IBotRequestUnitProduction`.

The Tactical AI does not replace these modules. It publishes bounded production
intent through request interfaces; the existing builders keep ownership of
legality checks and normal production/placement orders.

## Support Powers

`SupportPowerBotModule` manages support powers using YAML-defined `SupportPowerDecision` entries.

Current flow:

- Each tick, ready powers are considered unless delayed.
- A coarse scan walks map regions and scores live actors plus visible frozen actors.
- A fine scan scores target cells inside the chosen region.
- If the target is acceptable, it queues a support-power order on the player actor's `SupportPowerManager.Self`.
- Failed scans set a deterministic delay using `world.LocalRandom`.

`SupportPowerDecision` uses considerations configured in YAML:

- relationship target, usually Enemy or Ally
- target types
- attractiveness
- optional value or health metric
- check radius

This is a good initial integration reference for Tactical AI support-power scoring, but it is still local and attractiveness-driven rather than synchronized with missions.

## Red Alert AI YAML

`mods/ra/rules/ai.yaml` registers the Red Alert bot profiles on the `Player` actor:

- `ModularBot@RushAI` with `Type: rush`
- `ModularBot@NormalAI` with `Type: normal`
- `ModularBot@TurtleAI` with `Type: turtle`
- `ModularBot@NavalAI` with `Type: naval`

`GrantConditionOnBotOwner` traits map each bot type to a condition:

- `enable-rush-ai`
- `enable-normal-ai`
- `enable-turtle-ai`
- `enable-naval-ai`

All downstream modules use `RequiresCondition` to activate only for selected bot profiles.

Major Red Alert module registrations:

- `ResourceMapBotModule`
- `SupportPowerBotModule`
- `HarvesterBotModule`
- `BaseBuilderBotModule`
- `PowerDownBotModule`
- `BuildingRepairBotModule`
- `SquadManagerBotModule`
- `McvManagerBotModule`
- `McvExpansionManagerBotModule`
- `UnitBuilderBotModule`
- `MinelayerBotModule`

The future `TacticalCommanderBotModule` should be registered in this file behind a new explicit condition such as `enable-tactical-ai`. A first safe profile can coexist with current base/economy/production modules, while disabling or greatly delaying `SquadManagerBotModule` only for the tactical profile once the tactical mission executors are ready to issue combat orders.

## Related Mod YAML

`mods/cnc/rules/ai.yaml`, `mods/d2k/rules/ai.yaml`, and `mods/ts/rules/ai.yaml` follow the same broad player-actor trait model:

- selectable `ModularBot` profiles
- `GrantConditionOnBotOwner` conditions
- shared bot modules with mod-specific actor type lists and production weights

The Tactical AI should be implemented in common code and enabled in RA first. Other mods can opt in later after actor-role fallback rules are generalized.

## Safe Integration Points

Recommended first integration points:

- New common C# namespace under `OpenRA.Mods.Common/Traits/BotModules/TacticalAI`.
- New `TacticalCommanderBotModuleInfo : ConditionalTraitInfo`.
- New `TacticalCommanderBotModule : ConditionalTrait<TacticalCommanderBotModuleInfo>, IBotEnabled, IBotTick, IBotRespondToAttack`.
- Per-player `TacticalAIState` created in `BotEnabled`.
- Optional `IGameSaveTraitData` once state affects decisions.
- YAML registration in `mods/ra/rules/ai.yaml` behind a new tactical bot condition.
- Logging disabled by default and gated by YAML/debug settings.

Risky integration points to defer:

- Replacing `SquadManagerBotModule` before mission assignment and retreat/refit are working.
- Directly modifying `UnitBuilderBotModule` choice logic.
- Live external Python or LLM control.
- Any logic that reads invisible enemy actors by default.

## Baseline Weaknesses

Observed from code inspection:

- Blob attacks: ground attack squads consume all eligible idle base units once a randomized count threshold is reached.
- Poor scouting: no explicit recon mission before major ground commitment.
- Weak retreat behavior: flee is local fuzzy strength logic, not mission-aware preservation/refit.
- Poor air/naval coordination: air and naval squads are separated, but not synchronized with ground missions.
- Poor support-power timing: support powers score target cells independently from attack timing.
- Weak reserve/defense behavior: assault creation explicitly does not preserve a mobile reserve; protection is reactive and target-local.
- Limited target priority: targeting is primarily nearest/reachable enemy and YAML attractiveness for powers, not mission objective value.

## Milestone 1 Candidate Changed Files

Likely files for Milestone 1:

- `OpenRA.Mods.Common/Traits/BotModules/TacticalAI/TacticalCommanderBotModule.cs`
- `OpenRA.Mods.Common/Traits/BotModules/TacticalAI/TacticalAIState.cs`
- `OpenRA.Mods.Common/Traits/BotModules/TacticalAI/DoctrineProfile.cs`
- `OpenRA.Mods.Common/Traits/BotModules/TacticalAI/DifficultyProfile.cs`
- `OpenRA.Mods.Common/Traits/BotModules/TacticalAI/WorldModel/*.cs`
- `OpenRA.Mods.Common/Traits/BotModules/TacticalAI/Intel/*.cs`
- `OpenRA.Mods.Common/Traits/BotModules/TacticalAI/Forces/*.cs`
- `OpenRA.Mods.Common/Traits/BotModules/TacticalAI/Missions/*.cs`
- `OpenRA.Mods.Common/Traits/BotModules/TacticalAI/Logging/*.cs`
- `mods/ra/rules/ai.yaml`
- GitHub wiki pages under `https://github.com/Pummelchen/OpenRA/wiki`
- optional focused tests under `OpenRA.Test`

No gameplay behavior changes are made in Phase 0.
