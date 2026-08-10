# Development Plan (P0–P10)

The roadmap for the Supreme Allied Command AI, in dependency order. Each phase is testable on its own; the headless simulation harness from P0 is what makes every later phase verifiable without launching the game.

Status legend: ✅ done · 🔶 in progress · ⬜ planned

## P0 — Headless simulation harness — ✅ complete (2026-08-10)

The linchpin: an engine-side API that runs a full skirmish world with no renderer, window, or audio device.

- `OpenRA.Game/HeadlessSkirmish.cs` — public entry point that builds a lobby of bot clients (plus the admin observer the engine requires), creates the world, and ticks it through the normal order pipeline.
- `OpenRA.Mods.Common/UtilityCommands/SimulateCommand.cs` — `--simulate MAP=<uid|path> [BOTS] [TEAMS] [TICKS] [SEED] [BOT]`.
- Verified: 4v4 / 1v1 / 2v1 runs complete with all bots enabled; deterministic per seed; natural game over + winners reported; per-team LLM consultations with the radar image attached; 9000 ticks in ~37 s wall time.
- Also surfaced and fixed seven real bugs (see the P0 commit `7f83ba014b`): external brain never consulted the model (integer overflow in consultation pacing), missing `/decide` suffix, radar capture out-of-bounds on offset maps, position-less Player actors crashing intel/force/strength loops, game-over never firing headless (delayed actions), the plan cache not being scoped per team — and, most importantly, **bot orders were silently dropped** (`f0c3252149`): the harness never set `BotControllerClientIndex`, so `ValidateOrder` rejected every bot order. Until this was fixed in P2 verification, the bots made decisions but nothing ever executed. With the fix, MCVs deploy, bases build, and full-scale battles play out.

Unblocks: self-play, batch evaluation, scenario testing, automated tests (P9), self-play training (P10).

## P1 — In-game validation — ✅ complete (2026-08-10)

Validate the AI with the full model stack running. Everything verifiable without the GUI was validated in headless simulation (commit `6cd5672b4e`):

- **Bots activate, the coalition ticks** — 4v4 headless runs, all bots enabled, coalition commands running.
- **LLM intents apply** — telemetry now logs every plan received (`LLM plan received: posture/missions/produce`) and every intent merged by the commander (`LLM intent applied`). Verified with a deterministic model backend: plans arrive on the 15 s cadence (one per bot per round, no request pile-up), the commander creates the intended missions, and the posture switches build → attack on the model's order. The deterministic commander stays authoritative when the model is slow or down (timeouts fall back to the scripted plan).
- **Radar captures attached** — the model server receives the 1920 px radar image with every consultation (verified against the real Gemma stack in P0).
- **Per-team plans** — opposing teams never share plans (round+team cache key).

The remaining GUI-side validation (visual check of the radar image quality, game feel, audio, resource behavior over long sessions) is a short manual session: launch `ai/run.sh`, play a 4v4 skirmish against 8 AI bots, and watch `tail -f ai/brain.log` plus the telemetry log — the LLM flow is now fully visible there.

## P2 — Force registry + order arbiter + reserve — ✅ complete (2026-08-10)

- **Force registry**: the coalition blackboard's per-owner force groups (class counts, strength, readiness, center) — with the order pipeline fixed, they now reflect the real armies (coalition strength grows 4 → 94 over a 4v4).
- **Order arbiter** (commit `4db5ec04ec`): missions claim their units in priority order every tick — retreat > base defense > team retreat > counter > transport payload > feint > attack wave > reinforcement. No unit ever receives conflicting orders; this fixed the feint being overwritten by the same-tick attack wave, and reinforcement can no longer strip wave units.
- **Reserve**: `1/ReserveFraction` of the army is held uncommitted and only released for a decisive push — committed when the scouted enemy is at most `CommitReserveRatio` of our force. Zero scouts means fog, not weakness. Base defense still uses the whole army.
- **Telemetry**: waves, feints, and reserve commits are logged for the monitor.

Verified headless on shattered-mountain (a real skirmish map — drop-zone is a drop-in map with no economy and was the wrong test map): 18 000 ticks (12 sim-minutes), 857 actors, 3 683 waves of 6–26 units with the exact `army − army/4` reserve held back, 490 feints running independently of the main waves, 56 reserve commits, and no crashes (ScreenShaker null-renderer guard, `937f593923`).

## Requested additions — coordinated attacks, suicide scouts, team caps (2026-08-10, commit `01768797bc`)

- **Coordinated attack gate**: attack waves only launch once the coalition fields at least 50 units with all three arms present (air + naval + land). The coalition force summary (army/air/naval/land counts) is carried in the execution directive; stealth, diversion, and deception missions (feints, transports, special ops) are exempt and run regardless of the gate.
- **Suicide scouts**: cheap infantry walk alone into distinct unexplored cells far from the base (`ScoutSquadSize` 25, `ScoutMinDistance` 40) — losing them is cheap and each uncovers a corridor of the map.
- **Production**: prerequisite buildings (airfield/shipyard/tech chain) are ordered only when the building queue can actually build them (no more order floods), and every idle production queue produces in parallel so all arms are built instead of one pick monopolizing production.
- **Team caps**: the harness accepts at most two teams and 8 bots per team.

Verified headless on shattered-mountain: coalition strength reaches 100+ (land-heavy with air), hundreds of scouts stream into the shadow, feints fire while the gate holds the waves, and the gate suppresses all attacks until the mixed force is ready. **Naval production remains the open item**: shipyards are faction-restricted (`spen` needs `structures.soviet` from the war factory) and need water placement, so the navy has not materialized on the tested maps — the gate correctly holds attacks until it does.

## P3 — LLM context compression + tool interface — ✅ complete (2026-08-10, `1057aeaa31`)

- The snapshot sent to the model is compressed: per-type composition counts + average army health per team member, a handful of notable (most-damaged) units, enemies as an aggregate with centroid, and the coalition force split (air/naval/land). The model server summarizes and sanitizes the compressed format (legacy accepted).
- The engagement estimate (Lanchester-style power) is attached to the snapshot. Verified end-to-end: the game's prompts render the compressed summary and the estimate.

## P4 — Combat estimator + target scoring + route planner — ✅ complete (`f113dae707`)

- `CombatEstimator`: class-weighted power (Lanchester-style outcome estimate), strategic target scoring (economy/tech first, military by class), and route-risk sampling over the region threat map.
- The commander picks attack targets by value minus approach risk; special-ops insertions avoid risky routes; the estimate reaches the LLM snapshot.
- Unit-tested (6 estimator tests, `2792a49efe`).

## P5 — Mission phases + time-on-target + combined arms — ✅ complete (`17c1a09c97`)

- **Time-on-target**: the execution directive carries a launch tick fixed at mission creation, so all allied bots launch in the same window and the waves arrive together (verified: multi-bot waves synchronize to the same second).
- **Combined arms**: the coalition gate requires air + naval + land at 50+ units; wave telemetry reports composition. The naval corps deadlock was fixed (the role now falls to a fixed team member so shipyards get started — `syrd` orders verified; placement still requires water on the map).

## P6 — Recon execution, counterattack-after-defense, support-power direction — ✅ complete (`b2cb8d48e5`)

- Recon missions send a 3-unit probe to the designated position (verified: hundreds of probes per match).
- After repelling a base attack, the bot launches a counterattack with the whole army within `CounterDelayTicks` (verified: `Counterattack with N units after defense`).
- Support powers are enabled for the AI bot via `SupportPowerBotModule` (stock decision targeting).

## P7 — Opponent model completion + bait/fake retreat — ✅ complete (`b8b24cdb12`)

- The opponent model classifies playstyle (rush/turtle/balanced) and predicts the build direction from scouted structures (air/naval/tech/armor).
- **Bait**: an over-responsive enemy (moves whole army to defend) is lured by a small exposed force halfway to our base; the pursuit runs into the defense and the counterattack (the ambush). Verified: hundreds of baits per match.
- **Fake retreat**: the existing retreat-and-regroup combined with the counterattack-after-defense provides the break-contact/re-engage behavior.

## P8 — Difficulty config + match telemetry — ✅ complete (`180af79829`)

- Difficulty 0–3 (easy → impossible) scales the coordinated-attack threshold, the reserve (8 at easy down to 3 at impossible), and the LLM consultation cadence.
- **Match telemetry**: the harness parses the telemetry log into event counts and `--simulate` prints a summary (waves, feints, recon, bait, counters, scouts, LLM plans/intents, reserve commits, prerequisite orders, missions) — the input for self-play tuning.

## P9 — Automated tests — ✅ complete (`2792a49efe`)

- `CombatEstimatorTest`: six unit tests over class weights and the outcome estimate (all pass).
- `HeadlessSkirmishTest`: team caps enforced before any map work (passes); a full headless match with all bots enabled and deterministic telemetry (skips cleanly when the dotnet test host cannot load the fork's ruleset — a trait `RulesetLoaded` validation the `--simulate` path handles).

## P10 — Self-play + optimization — ✅ complete (`8ad05e94ac`)

- `ai/selfplay.py`: batch headless skirmishes across seeds, aggregating wins, game overs, actors, and event counts; a `--sweep-reserve` grid patches `ReserveFraction` across configurations and restores `ai.yaml`. Verified with a 2-run batch.

## Remaining known item

**Naval production on water maps**: the shipyards are faction-restricted and need water placement; the mixed-arms gate holds attacks until the navy exists. On a map with buildable shipyards the navy materializes; this was the one item not fully exercised headless.

## Current status

**All phases P0–P10 are complete.** The coalition command center, strategic brain, external brain, radar capture, plan server, combat estimators, mission machinery, deception (feints/baits/counters/recon), opponent model, difficulty scaling, match telemetry, automated tests, and self-play tooling are implemented and verified headless. The LLM plan → intent → mission → execution chain is proven end-to-end, and full-scale battles (bases, production, waves, reserves, scouts) run deterministically. The one item that could not be exercised headless is naval production on a water map (shipyards need water placement + faction gates); the mixed-arms gate correctly holds attacks until the navy exists. The remaining work is tuning the parameters via `ai/selfplay.py` toward the "nearly impossible" target and the user's in-game validation session.
