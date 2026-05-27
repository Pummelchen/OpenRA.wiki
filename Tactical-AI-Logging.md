# Tactical AI Logging

Phase 1 added a deterministic logging foundation for Tactical AI development. Later phases use the same event primitives for observations, mission decisions, orders, support-power selections, production intent, retreat triggers, and outcomes.

## Goals

- Make every major Tactical AI decision explainable.
- Support after-action review without changing gameplay decisions.
- Keep logs deterministic and replay-safe.
- Keep logging disabled by default.
- Avoid shared mutable static state.
- Allow future export to JSONL and SQLite.
- Allow offline Python analysis without live external model control of game units.

## Determinism Rules

Logging must not affect decisions:

- Do not use wall-clock time in gameplay logs.
- Use `World.WorldTick` and per-logger sequence ids.
- Do not consume `world.LocalRandom` only for logging.
- Do not call external processes or models from bot ticks.
- Do not block the game thread on file I/O in hot paths.
- Sort any unordered data before serializing if the order is visible in the log.
- Do not mutate game state from logging code.
- Keep one logger instance per tactical bot/player.

## Initial C# Scaffold

The initial compile-only classes live under:

`OpenRA.Mods.Common/Traits/BotModules/TacticalAI/Logging`

Classes:

- `TacticalLogCategory`
- `TacticalLogEvent`
- `TacticalLogSink`
- `TacticalAARLogger`
- `TacticalOpenRALogSink`

`TacticalOpenRALogSink` writes compact debug messages through OpenRA's normal `Log.Write("debug", ...)` path when a YAML profile explicitly sets `LoggingEnabled: true`. Future implementations can include:

- `TacticalNullLogSink`
- `TacticalJsonlLogSink`
- `TacticalBufferedLogSink`
- `TacticalSQLiteExportSink`

The first active use was Phase 2 observational logging from `TacticalCommanderBotModule`. Milestone 1+ uses the same logger while issuing normal OpenRA orders through the bot queue. Logging still does not mutate world state or feed nondeterministic values back into decisions.

## Event Categories

The log category enum is seeded with the Phase 1 requirements:

- match start
- bot identity
- doctrine profile
- difficulty profile
- tick snapshot
- own unit counts
- enemy contacts
- intel confidence
- threat summary
- opportunity summary
- mission proposal
- mission decision
- mission phase transition
- unit assignment
- order issued
- retreat trigger
- support power target selection
- neural instruction
- adaptive training
- resource budget
- mission result
- losses
- match outcome

Future phases may add more categories, but should keep names stable once used in analysis scripts.

## Suggested Event Shape

Each event should contain:

- sequence id
- world tick
- player internal name
- bot type
- category
- subject
- message
- key/value fields

Key/value fields should use stable string keys, for example:

- `mission_id`
- `mission_type`
- `phase`
- `target_cell`
- `target_actor_type`
- `confidence`
- `score`
- `reason`
- `accepted`
- `unit_count`
- `roles`

## Future JSONL Output

JSONL is useful for quick inspection and Python tooling:

```json
{"sequence":42,"tick":7200,"player":"Multi0","bot":"tactical","category":"MissionDecision","subject":"mission:7","message":"Approved recon mission","fields":{"score":"0.82","reason":"enemy base intel stale"}}
```

The future JSONL sink should:

- open the file only when logging is explicitly enabled
- buffer writes and flush at controlled intervals
- escape strings deterministically
- write fields sorted by key
- avoid using local time in event records

## Future SQLite Schema

Proposed tables:

- `matches`
- `players`
- `ticks`
- `unit_snapshots`
- `enemy_contacts`
- `intel_cells`
- `missions`
- `mission_events`
- `mission_assignments`
- `orders`
- `support_power_usage`
- `losses`
- `outcomes`

SQLite export can be done either:

- offline from JSONL using Python, preferred for early milestones
- directly from a sink after careful buffering and determinism review

Direct SQLite writes from the simulation loop should be avoided until profiling proves they are safe.

## Python Tooling Plan

Create `tools/tactical-ai/` later with:

- `export_logs.py`
- `summarize_match.py`
- `compare_matches.py`
- `mission_success_report.py`
- `unit_loss_report.py`
- `heatmap_report.py`

Early scripts should read JSONL and optionally populate SQLite. They must not be required to run OpenRA.

## Neural Instruction Logs

The Tactical AI now emits deterministic in-engine neural instruction logs:

- LSTM-based recurrent strategic directives
- attention-based target, role, and unit directives
- spatial graph route, staging, fallback, chokepoint, and landing directives
- combined mission-bias values consumed by the mission board
- per-unit instruction labels for all known friendly units

These directives are generated inside the simulation from fair tactical state.
They do not call external processes and remain replay-safe.

Adaptive training logs are separate. `Shadow` mode records trainer feedback
without changing decisions; `Live` mode logs imported bounded trainer bias that
may influence mission utility and unit priority.

Resource budget logs include active Tactical AI player count, load tier, model
instance soft memory budget, aggregate planned model memory, soft memory pool,
memory-pressure state, and whether optional trainer/demo work is enabled.

## Soak-Test Hardening

Long skirmish runs can produce extremely noisy attack notifications because
OpenRA reports damage for individual weapon impacts, repairs, husks, and other
state changes. Tactical AI now filters attack notifications before they touch
the intel map or AAR stream:

- ignore repair or healing events (`damage <= 0`)
- ignore husks
- ignore non-enemy, self, allied, or neutral attackers
- throttle accepted attack-contact log events per damaged/attacker actor pair

Accepted attack notifications are logged as `EnemyContact`, not
`MissionProposal`. Actual mission proposal events are reserved for MissionBoard
utility candidates, so AAR mission statistics are no longer dominated by raw
damage callbacks.

Loss reporting is now produced by the per-player `TacticalLossTracker`. The
tracker compares consecutive force-registry snapshots and emits `Losses` events
when tracked combat units, aircraft, naval units, harvesters, engineers, or
buildings leave the tactical force registry. Each event records actor id/type,
roles, last known cell, last damage state, loss kind, and the mission assignment
if the lost actor belonged to an active tactical mission.

## Enablement Plan

Phase 2 should add YAML fields to `TacticalCommanderBotModuleInfo`, for example:

- `LoggingEnabled`
- `LogTickInterval`
- `LogPath`
- `DoctrineProfile`
- `DifficultyProfile`

Defaults should keep logging disabled. A future `university_demo` profile can turn full logging on explicitly.

The Red Alert test `tactical` bot profile enables `LoggingEnabled: true` so scaffold behavior can be verified during development. The C# default remains false, and existing bot profiles are unaffected.

## Acceptance Criteria For Phase 1

- Existing AI builds and runs with logging classes present.
- Logging is disabled unless a future module explicitly creates and uses a sink.
- The scaffold has no static mutable state.
- The scaffold does not issue orders.
- The scaffold does not read hidden enemy state.
- The scaffold does not change bot behavior.
