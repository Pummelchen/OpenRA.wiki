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

## P3 — LLM context compression + tool interface — ⬜

- Compress the team snapshot so the model's limited context is spent on what matters (aggregate compositions, threat deltas, decisive events) instead of raw unit lists.
- Structured tool interface over the C#↔LLM contract (`ai/COMMAND_API.md`): missions, intel queries, engagement estimates, threat fields — so the model can ask for what it needs instead of receiving everything.

## P4 — Combat estimator + target scoring + route planner — ⬜

- **Combat estimator**: predict engagement outcomes from composition, terrain, and status (who wins, at what cost).
- **Target scoring**: value enemy targets (economy vs military vs tech) by impact and risk.
- **Route planner**: plan approach routes that respect terrain risk, anti-air coverage, and friendly support ranges.

## P5 — Mission phases + time-on-target + combined arms — ⬜

- Missions gain explicit phases (approach → assault → withdraw) with per-phase behavior and abort conditions.
- **Time-on-target**: coordinate multiple forces (armor push + air strike + naval landing) to hit the same target at the same moment.
- **Combined arms**: mission composition rules that pair armor with infantry support, air cover, and engineering.

## P6 — Recon execution, counterattack-after-defense, support-power direction — ⬜

- Real recon missions: patrol routes, probe-and-report, aggressive scouting of the least-explored regions.
- Counterattack-after-defense: when the enemy's attack is repelled, launch the counter into the weakened enemy force instead of re-turtling.
- Support-power direction: choose where and when to direct superweapons/support powers based on target scoring and threat fields.

## P7 — Opponent model completion + bait/fake retreat — ⬜

- Complete the opponent model: playstyle classification (rusher/turtler/eco), build-order prediction, reaction tendencies (does it over-respond to raids? does it chase?).
- **Bait**: deliberately expose a weak target to draw the enemy into an ambush.
- **Fake retreat**: break contact, lure the pursuer into kill zones, then re-engage.

## P8 — Difficulty config + match telemetry — ⬜

- Difficulty settings that scale the AI from fair-but-tough to the full "nearly impossible" target (consultation cadence, coordination depth, deception frequency, handicap).
- Post-match telemetry: decisions, missions, LLM prompts/replies, engagements — aggregated so tuning is data-driven.

## P9 — Automated tests — ⬜

Unit and integration tests on the bot logic, run headless via the P0 harness: deterministic scenarios (fixed maps, fixed seeds), regression tests for each module, and CI integration.

## P10 — Self-play + optimization — ⬜

- Self-play: AI-vs-AI batch evaluation over many seeds/maps to find weak spots (the P0 harness is the engine for this).
- Optimization: tune parameters (posture thresholds, mission priorities, production mixes) from match telemetry; optionally use the telemetry to refine the LLM prompt.

## Current status

P0, P1, and P2 complete. The coalition command center, strategic brain, external brain, radar capture, and plan server are implemented; the headless harness now drives real full-scale battles (bases, production, waves, feints, reserves) and the LLM plan → intent → mission → execution chain is proven end-to-end. The remaining phases build the depth described above on that foundation.
