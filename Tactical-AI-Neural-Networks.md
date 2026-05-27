# Tactical Neural Networks

Phase 16 now uses deterministic in-engine tactical networks instead of an
external agent bridge.

Implemented runtime components:

- `TacticalNeuralCoordinator`
- `LstmTacticalNetwork`
- `AttentionTacticalNetwork`
- `TacticalSpatialGraphNetwork`
- `TacticalOnlineLearningModel`
- `TacticalNetworkDirective`
- `TacticalNetworkInput`

Each Tactical AI player receives its own coordinator inside `TacticalAIState`.
There is no shared mutable static neural state.

## LSTM Network

`LstmTacticalNetwork` is a lightweight multilayer recurrent model. It keeps
per-player hidden and cell state and emits whole-plan mission biases for recon,
defense, assault, raids, air strike, naval control, amphibious landing, and
ambush behavior.

The implementation uses deterministic integer arithmetic. It does not use
wall-clock time, external files, Python, or external model servers.

## Attention Network

`AttentionTacticalNetwork` scores known enemy contacts, map features, own unit
roles, and tactical pressure. It emits:

- mission utility biases
- role priorities
- per-unit instruction labels for all known friendly units

The mission board uses these outputs as bounded guidance. The network does not
directly mutate world state and does not bypass OpenRA orders.

## Spatial Graph Network

`TacticalSpatialGraphNetwork` builds a bounded per-player graph from fair
tactical state:

- own base, fallback, staging, ambush, and landing nodes
- known or inferred enemy contact nodes
- friendly unit role-cluster nodes
- route-risk, chokepoint, bridge, anti-air, naval, and stale-threat features

It runs deterministic integer message passing over this graph and emits bounded
mission, role, and unit-priority guidance. Its main purpose is to make the AI
reason about where and how to fight: staging areas, safe approaches, retreat
routes, chokepoint holds, ambush positions, sea lanes, and landing zones.

## Deterministic Online Learner

`TacticalOnlineLearningModel` is the game-safe replacement for a live external
commander model. Each Tactical AI player keeps a small fixed-point learner that
records recent OpenRA telemetry samples and periodically updates mission and
role weights. Inputs include force readiness, known contacts, enemy pressure,
terrain class, route risk, staging/landing/ambush threat, and recent reward
signals such as intel gained, economy contacts found, own losses, and base
pressure.

The learner uses deterministic integer arithmetic, bounded history, bounded
weights, and bounded output bias. It never reads real-world doctrine material,
never calls Python, and never sees hidden enemy state.

## Configuration

Red Alert `Tactical AI` enables the coordinator through:

```yaml
EnableTacticalNeuralNetworks: true
NeuralNetworkTickInterval: 75
NeuralMissionBiasLimit: 45
NeuralInstructionLogUnitLimit: 128
EnableDeterministicOnlineTraining: true
OnlineTrainingInterval: 4500
OnlineTrainingBiasLimit: 25
OnlineTrainingHistorySize: 24
EnableSpatialGraphNetwork: true
SpatialGraphMessagePasses: 2
SpatialGraphMaxContacts: 24
EnableResourceBudgeting: true
ResourceBudgetModerateTacticalPlayers: 5
ResourceBudgetHighTacticalPlayers: 9
ResourceBudgetExtremeTacticalPlayers: 13
ResourceBudgetMinimumSpatialGraphContacts: 8
ResourceBudgetMinimumSpatialGraphPasses: 1
NeuralModelSoftMemoryBudgetMB: 1024
NeuralModelInstancesPerTacticalPlayer: 3
ResourceBudgetTotalSoftMemoryPoolMB: 24576
AdaptiveTrainerSoftMemoryBudgetMB: 1024
```

The coordinator is replay-safe because all in-engine models run inside the
deterministic bot tick and consume only fair Tactical AI state.

## Resource Budgeting

The neural coordinator uses `TacticalAIResourceBudget` to keep 10+ tactical
computer players practical on consumer hardware. The budget is derived from the
active Tactical AI player count each tick and remains deterministic. It scales
neural update intervals, caps spatial graph contacts and message-passing rounds,
reduces neural instruction log volume, and disables high-cost optional exports
under high or extreme load.

The in-engine LSTM, attention, and spatial graph models remain CPU-only integer
advisors. They do not allocate GPU tensors or call Python during deterministic
gameplay. Optional PyTorch/TensorFlow trainer work is controlled separately by
adaptive-training settings and is suppressed by the budget before high-load
matches can spawn one trainer process per bot.

The memory limits are soft planning budgets. Each of the three in-engine model
advisors defaults to a 1024 MB budget envelope, but the actual deterministic C#
objects are far smaller and are not isolated OS processes. The resource budget
uses the envelope to plan aggregate load and throttle optional work; it does not
kill a model if process memory briefly exceeds the envelope.

Adaptive training is a separate optional layer documented in
`17-adaptive-training.md`. It can update bounded tactical bias during a skirmish,
but live adaptive mode is not replay-deterministic.
