# Adaptive Skirmish Training

Tactical AI has two OpenRA-only learning paths.

The default path is deterministic in-engine online training. It runs inside
`TacticalNeuralCoordinator`, updates every `OnlineTrainingInterval` ticks, and
uses only fair OpenRA telemetry. It is replay-safe because it uses fixed-point
integer math and no wall-clock or external model calls.

The optional path is Python adaptive training for skirmish/demo tuning. It is
explicitly separate from replay-safe play.

Modes:

- `Disabled`: no snapshot export, no trainer import, replay-safe default
- `Shadow`: export snapshots and import trainer directives for logging only
- `Live`: apply imported trainer directives as bounded mission/role/unit bias

The trainer never issues orders directly. It can only write a directive with
mission biases, role priorities, and optional unit instructions. The in-engine
mission board still validates fog of war, unit availability, route risk,
reserves, retreat, defense preemption, and normal OpenRA order legality.

## Runtime Flow

For each Tactical AI player:

1. `AdaptiveTrainingCoordinator` captures fair tactical snapshots.
2. Snapshots are appended to
   `AdaptiveTrainingDirectory/<player>/snapshots.jsonl`.
3. `tools/tactical-ai/adaptive_trainer.py` trains a small OpenRA-only LSTM +
   attention + graph model with PyTorch or TensorFlow every few minutes.
4. The trainer writes `directive.yaml`.
5. OpenRA imports the directive asynchronously.
6. `Live` mode applies bounded adaptive bias. `Shadow` mode only logs it.

## Python Trainer

Example manual launch:

```sh
python3 tools/tactical-ai/adaptive_trainer.py \
  --watch \
  --backend auto \
  --train-seconds 180 \
  --directory tactical-ai-training \
  --player Multi0
```

`--backend auto` prefers PyTorch, then TensorFlow, then a heuristic warmup or
fallback. On Apple M3, PyTorch uses MPS when available.

The trainer consumes only `snapshots.jsonl` generated from the running OpenRA
match. It does not use real-world military documents or operational doctrine
data.

Production self-test:

```sh
python3 tools/tactical-ai/adaptive_trainer.py \
  --self-test \
  --backend all \
  --memory-budget-mb 1024 \
  --epochs 1
```

The self-test builds synthetic OpenRA telemetry, checks the selected backend
paths, writes a temporary directive, and reports unavailable optional ML
backends without failing when the heuristic fallback works. Training uses a
deterministic seed by default (`--seed 1337`) and now covers the same mission
surface used by the in-engine Tactical AI, including paratroopers, naval,
amphibious, chokepoint, surprise assault, counterattack, engineer, retreat,
and decoy missions. Role outputs include ordinary combat roles plus aircraft
transports, special forces, commandos, infiltrators, and decoys so trainer
directives do not silently discard those tactical signals.

## In-Game Configuration

```yaml
AdaptiveTrainingMode: Shadow
AdaptiveTrainingDirectory: tactical-ai-training
AdaptiveTrainingExportInterval: 250
AdaptiveTrainingImportInterval: 4500
AdaptiveTrainingBiasLimit: 35
EnableAdaptiveTrainerProcess: false
AdaptiveTrainerBackend: auto
AdaptiveTrainerTrainSeconds: 180
AdaptiveTrainerSoftMemoryBudgetMB: 1024
```

Set `AdaptiveTrainingMode: Live` to let learned feedback influence tactical
decisions. Set `EnableAdaptiveTrainerProcess: true` only when Python and the
chosen ML backend are installed and available to the OpenRA process.

`TacticalAIResourceBudget` can slow snapshot/import intervals, disable trainer
process launch at high Tactical AI player counts, and pause adaptive training at
extreme load. This prevents 10+ computer-player games from starting one active
Python training workload per bot.

When a trainer process is started, OpenRA passes `--memory-budget-mb` to the
Python script. The script treats this as a soft cap: it scales the training
window, epoch count, and model width down for smaller budgets, but it does not
install an OS hard memory limit or kill the process for a small temporary
overshoot.

Live adaptive training is intentionally not replay-deterministic.
