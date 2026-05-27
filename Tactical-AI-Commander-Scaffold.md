# Tactical Commander Scaffold

Phase 2 added the deterministic Tactical AI commander module for Red Alert skirmish testing. Later milestone work extended it from observation into mission execution while preserving one independent `TacticalAIState` per bot player.

## Added Runtime Types

The scaffold lives under `OpenRA.Mods.Common/Traits/BotModules/TacticalAI`.

- `TacticalCommanderBotModuleInfo`
- `TacticalCommanderBotModule`
- `TacticalAIState`
- `BotIdentity`
- `DoctrineProfile`
- `DifficultyProfile`
- `TacticalAITickScheduler`
- `DebugExplainabilityState`
- `TacticalOpenRALogSink`

The module is a player actor trait:

```csharp
TacticalCommanderBotModule : ConditionalTrait<TacticalCommanderBotModuleInfo>,
    IBotEnabled, IBotTick, IBotRespondToAttack, INotifyWinStateChanged, IGameSaveTraitData
```

## Activation

`ModularBot.Activate` calls `IBotEnabled.BotEnabled` on player actor traits after selecting the `ModularBot` whose `Type` matches the lobby bot type.

For the tactical profile:

1. Red Alert YAML grants `enable-tactical-ai`.
2. `TacticalCommanderBotModule` becomes enabled by `RequiresCondition`.
3. `BotEnabled` creates one `TacticalAIState` for that player.
4. The state stores identity, doctrine, difficulty, scheduler, explainability state, and a per-player logger.

There is no shared mutable static Tactical AI state.

## Red Alert YAML Registration

`mods/ra/rules/ai.yaml` now defines:

- `ModularBot@TacticalAI`
- `GrantConditionOnBotOwner@tactical`
- `TacticalCommanderBotModule`

The new selectable bot type is:

```yaml
Type: tactical
```

The test profile currently reuses the existing non-combat economy and production modules:

- `ResourceMapBotModule`
- `HarvesterBotModule@normal-turtle`
- `BaseBuilderBotModule@normal`
- `PowerDownBotModule`
- `BuildingRepairBotModule`
- `UnitBuilderBotModule@normal`

It intentionally does not enable:

- `SquadManagerBotModule`
- `SupportPowerBotModule`
- `MinelayerBotModule`
- MCV expansion modules

The Tactical AI module now owns tactical combat orders for the `tactical` profile instead of enabling `SquadManagerBotModule`.

## Doctrine Profiles

Supported doctrine names:

- `balanced`
- `aggressive`
- `defensive`
- `raider`
- `airpower`
- `naval`
- `ambush`

Doctrine data stores deterministic bias values and tags. Mission selection now
uses those values alongside difficulty, readiness, playbook, route-risk, neural,
and adaptive-training bias.

## Difficulty Profiles

Supported difficulty names:

- `easy`
- `normal`
- `hard`
- `expert`
- `university_demo`

Difficulty currently stores deterministic knobs for reaction delay, simultaneous mission budget, intel threshold, retreat discipline, support-power precision, and risk tolerance. It does not grant cheating information or resource bonuses.

## Tick Scheduling

`TacticalAITickScheduler` bounds high-level observation work by:

- `TickInterval`
- `LogTickInterval`
- a deterministic offset from player client index

The scheduler does not use wall-clock time or consume `world.LocalRandom`.

## Current Observations

On scheduled ticks the module observes only fair in-world information:

- own actor count
- own building count
- own mobile count
- own aircraft count
- own idle count
- visible enemy count
- visible enemy actor types

Enemy actors are counted only when `CanBeViewedByPlayer(player)` returns true. Debug omniscience is stored as an explicit flag but is not used by the scaffold.

`IBotRespondToAttack` records attack notifications for future defensive mission proposals. It logs the damaged actor, damage state, visible attacker metadata when available, and the fact that no orders are issued.

`INotifyWinStateChanged` records the tactical bot player's win/loss outcome for after-action review.

## Save And Load

The module implements `IGameSaveTraitData` and writes minimal metadata for
diagnostics. On load, transient tactical state is reset and rebuilt from fair
world observations and YAML configuration. Active mission assignments,
advisor state, patrol indexes, and cached route/intel data are intentionally
re-evaluated on the next bot tick instead of being treated as authoritative
saved world state.

This keeps save/load behavior aligned with the module boundary: Tactical AI
may issue normal OpenRA orders, but it must not directly mutate or restore
simulation state. If future work adds persistent tactical commitments that
must survive a save exactly, those commitments need explicit deterministic
serialization and versioning here.

## Determinism And Safety

Current guarantees:

- no direct world mutation
- tactical actions go through normal `bot.QueueOrder` calls only
- no live LLM or external process calls
- no wall-clock time
- no hidden enemy information by default
- no shared mutable static state
- one `TacticalAIState` per tactical bot player
- existing bot profiles remain registered as before

## Next Step

Phase 3 should add `WorldModel`, `IntelMap`, `EnemyContact`, and `EnemyBaseModel` behind the same per-player `TacticalAIState`. The first implementation should continue observing and logging before any mission executor receives permission to issue orders.
