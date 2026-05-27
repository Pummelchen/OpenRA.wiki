# Tactical AI Audit

## Scope

This audit covers the Tactical AI project inside the OpenRA repository:

- Tactical AI C# modules under `OpenRA.Mods.Common/Traits/BotModules/TacticalAI/`
- Red Alert skirmish AI configuration in `mods/ra/rules/ai.yaml`
- Tactical AI documentation and Python analysis tooling
- Integration boundaries with normal OpenRA bot modules, production, support powers, orders, save/load, and tests

The audit is not a full upstream OpenRA engine rewrite review. Engine code is inspected only where Tactical AI depends on it.

## Audit Plan

1. Architecture and integration
   - Confirm one `TacticalAIState` per bot player.
   - Confirm no mutable shared tactical state between bot players.
   - Confirm `ModularBot`/YAML registration still composes with existing builders, harvesters, support powers, and minelayers.
   - Check that Tactical AI issues normal OpenRA orders and does not mutate world state.

2. Determinism, replay, and save/load
   - Review collection ordering before decisions and tie breaks.
   - Review use of time, randomness, file IO, and external trainer/process behavior.
   - Check save/load behavior for state that may assign units or suppress missions.
   - Confirm debug/omniscient behavior remains opt-in.

3. World model, intel, terrain, and force registry
   - Check visibility/fog behavior and stale intel decay.
   - Check role classification against common RA actors.
   - Check terrain route/staging/fallback code for bounded work and safe defaults.

4. Mission board and order execution
   - Review proposal gates, mission selection, unit assignment, retreat conditions, and active mission cleanup.
   - Review grouped order usage, stance orders, support-power orders, and transport/capture orders.
   - Verify defense can preempt assembly/offense reservations.

5. Team coordination
   - Check deterministic assembly-point calculation across allied bots.
   - Check map-size thresholds, minimum configured point count, and 1/2/3 point selection.
   - Verify 25-unit persistent restock queues, weakest-base lane targeting, reservations, and suppression of individual attacks.
   - Verify money-truck sharing uses `DeliverCash` orders and does not mutate resources directly.

6. Production, posture, special operations, and support powers
   - Check production intent does not block normal builders or request impossible units unnecessarily.
   - Check posture/patrol/scouting does not fight mission reservations.
   - Check special operations and support powers are gated with current team/offense policy.

7. Python tooling and docs
   - Run lightweight syntax checks on tactical Python tools.
   - Verify docs match current behavior and important replay/desync limitations are stated.

8. Validation
   - Run whitespace/diff checks.
   - Build with `make all`.
   - Run mod/rules validation with `make test`.
   - Run unit tests with `make tests`.
   - Review final diff, commit, and push.

## Findings

The audit fixed the following issues:

- Visual enemy contacts now decay after they leave vision. Only explicit
  debug-omniscient contacts are exempt from confidence decay.
- Zero-confidence enemy contacts are pruned after a bounded stale-intel
  retention window, preventing dead contact records from accumulating forever.
- Known allies, known enemies, and visible enemy actors now exclude
  non-combatant, spectating, and defeated players.
- Mission order helpers now validate order support before queuing. Attack-move
  paths fall back to `Move` where legal and skip actors that cannot accept the
  order instead of emitting invalid orders for transports, specialists, or
  utility units.
- Amphibious boarding now respects cargo capacity before queuing passenger
  boarding orders.
- Team assembly counts now use the same eligible ground-force surface as local
  assembly reservations. Engineers, spies/thieves, mine layers, cash trucks,
  harvesters, aircraft, ships, and MCV-like transformers no longer inflate the
  shared 25-unit launch threshold. Commando escorts remain eligible but a
  shortage no longer blocks a stocked team pool after heavy losses.
- Team coordinated launch is skipped when no active enemy players remain.
- Per-player radial and air scout direction caches are pruned when actors die,
  preventing stale per-actor bookkeeping from growing across long matches.
- The deterministic online learner role schema now includes the special-force
  roles it already computes targets for. Python adaptive trainer mission/role
  outputs were aligned with `SurpriseAssault`, aircraft transports, special
  forces, commandos, and infiltrators.
- Save/load documentation and code comments now describe the current behavior:
  transient tactical state is rebuilt and re-evaluated after load instead of
  being treated as saved simulation state.
- Repair-only support units such as mechanics are now classified as repair
  assets instead of ground combat units when their armament can only target
  allies. This keeps mechanics out of attack pools while preserving them for
  refit and support demand.
- Cloak detectors are now explicitly tagged with the detector role, improving
  force-role reporting and future mission selection without changing combat
  behavior.
- Special-operations and amphibious boarding now distribute passengers across
  available transports using deterministic cargo-capacity accounting before
  queuing `EnterTransport` orders. This prevents over-ordering one transport
  while other transports remain unused.

Validation performed for this audit:

- `python3 -m compileall tools/tactical-ai`
- `python3 tools/tactical-ai/adaptive_trainer.py --self-test --backend heuristic --memory-budget-mb 1024 --epochs 1`
- `git diff --check`
- `make all DOTNET="$HOME/.dotnet/dotnet"`
- `PATH="$HOME/.dotnet:$PATH" make test DOTNET="$HOME/.dotnet/dotnet"`
- `PATH="$HOME/.dotnet:$PATH" make tests DOTNET="$HOME/.dotnet/dotnet"`: 489 passed, 2 skipped, 0 failed
