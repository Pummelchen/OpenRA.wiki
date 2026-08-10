# AI Model

## The model

**Gemma 4 E4B (4-bit, MLX quantized)** — `mlx-community/gemma-4-e4b-it-4bit`, ~4.5 GB, running locally on Apple Silicon via [MLX](https://github.com/ml-explore/mlx). It is the **strategic commander**: it decides the team's strategy, not the unit-level micro.

The model is vision-capable and receives the team's **strategic radar** every consultation: a 1920px full-map image showing terrain, water, mountains, the explored territory (unexplored areas darkened), and unit dots (green = own team, red = explored enemies). That is the bot's "screen" — the same picture the human would have if they watched the explored map.

## Serving stack

| Component | What it does | Port |
|---|---|---|
| `mlx_vlm.server` | Hosts the Gemma VLM (OpenAI-compatible chat completions endpoint) | 11435 |
| `ai/model_server.py` | The brain server: receives the team snapshot, attaches the radar image, calls Gemma, sanitizes the reply into a strict plan | 8765 |
| `ai/run.sh` | Launches both; `AI_MODEL_NAME` / `AI_VLM_PORT` / `AI_BRAIN_PORT` env vars configure it | — |

Monitoring while playing: `tail -f ai/brain.log` (every prompt and reply) and `tail -f ~/Library/Application Support/OpenRA/ai-telemetry.log` (every strategic decision).

## Hybrid hierarchy

The intelligence is deliberately split:

- **LLM (strategic)** — every 15 seconds the brain server receives:
  - `world.snapshot.v1`: team members with units, buildings, cash, and shared enemy intel (only what allied shroud has explored — fog-of-war fair)
  - the radar image
  - it replies with `command.intent.v1`: posture, attack/feint/counter targets, corps roles, production counters, missions, retreat flag
- **Deterministic C# (tactical)** — the strategic brain executes the plan: build orders, production cancellation, attack waves, retreats and regroup, base defense, transport insertions, feints. This layer always works, even with the model offline.

The deterministic layer is authoritative; the LLM's intent is merged into it, and any invalid or missing model reply is ignored (the bot falls back to its scripted commander). Model-driven orders are single-player only by design — they are not deterministic and would desync multiplayer and replays.

## Coalition: one brain, four bots

All allied bots fight as one force without any message passing:

- Every allied bot computes the **identical** `CoalitionBlackboard` (force groups per owner, enemy intel with confidence decay, threat fields, regions, opponent model) from the shared world state — deterministic, so there is no desync.
- The brain server caches **one plan per (round, team)**: all bots of a team post the same round key and receive the identical plan, while opposing teams keep their own plans.
- Corps roles specialize the bots: naval, main, escort.
- Missions (attack, defend, recon, feint, transport, special ops, counterattack, retreat) are stable objects with priority, target, phase, and abort conditions — the commander keeps executing until the objective is achieved or superseded.

## The C#↔LLM contract

Locked in `ai/COMMAND_API.md`: `world.snapshot.v1`, `mission.v1`, `command.intent.v1`, `threat_field.v1`, `engagement_estimate.v1`, `event.v1`, and the tool interface. The server sanitizes every model reply (`ai/model_server.py` `sanitize_team_plan`): degenerate targets are replaced by the enemy centroid, roles/missions are whitelisted, coordinates are clamped to the map.

## Determinism and fairness

- All enemy data in snapshots is gated by the allied shroud: the AI never sees through the fog.
- Sightings decay with confidence over time; stale intel is discarded.
- The deterministic commander produces identical behavior for identical seeds — verified by the headless harness (same seed → same outcome).
