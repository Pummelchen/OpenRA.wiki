# Expected Outcome: what the skilled human player is up against

The design target of this project is an AI team that is **nearly impossible to beat by skilled human players** — not through cheats (the AI obeys the same fog of war, economy, and production rules as the human), but through genuinely better play.

## What the human faces

In a skirmish against the Supreme Allied Command AI, the enemy is not four separate bots. It is **one army with one brain**:

- **Coordinated combined arms**: armor pushes with infantry support, air cover, and naval landings timed to arrive together. A human who fights "one front at a time" loses — the AI fights on several fronts simultaneously.
- **Radar-grade map awareness**: the AI sees everything the team has explored — every unit, every building, every gap in your defenses. It exploits that picture continuously, not in bursts.
- **Adaptive production**: it scouts your composition and shifts production to counter it (anti-air when it sees air, anti-armor when it sees armor), including aggressive production cancellation to pivot fast.
- **Deception**: feints draw your forces out of position; fake retreats lure your units into kill zones; the real attack goes where you were looking away.
- **Special operations**: scarce assets (Tanya, spies, engineers) are inserted behind your lines by naval and air transport into the least-defended, least-observed regions — your production, power, and tech are the targets.
- **Team-wide base defense**: an attack on one ally's base is an attack on the coalition's base; it defends all of them.
- **Opponent modeling**: it learns how you play — whether you rush, turtle, or over-respond to raids — and changes its plan accordingly.

## The AI's structural advantages

- **One plan, zero miscommunication**: all allied bots act on the identical plan, every round — no "my ally didn't come" moments.
- **A strategic review every 15 seconds**: the commander re-reads the full map and the team report constantly, so the plan tracks the battle as it develops.
- **No reaction-time ceiling**: the tactical layer reacts at engine tick speed.
- **Deterministic reliability**: the tactical layer never panics, never forgets, and never misclicks.

## What "nearly impossible" means in practice

- At full difficulty, beating the AI requires the human to use the same discipline the AI does: deny scouting (keep the fog over your side), feint yourself, counter-compose instead of chasing a favorite build, raid its economy, and force it to split its attention until its coordination breaks.
- A single human facing a full 4-bot coalition on an even map is expected to lose far more often than win. The challenge is calibrated for skilled competitive players; it is not meant to be fair.
- Difficulty configuration (planned in P8) scales the AI down — consultation cadence, coordination depth, deception frequency — so casual players can still have a game.

## Current state (honest assessment)

P0 (headless harness) is complete and verified. The coalition command center, strategic brain, external brain (Gemma consultations with radar vision), radar capture, feints, transport missions, retreat logic, and opponent-model scaffolding are implemented and have been exercised in headless 4v4 simulation — including the LLM round-trip. The remaining phases (P1–P10) harden and deepen this toward the "nearly impossible" target: better target selection, true time-on-target coordination, recon, counterattack-after-defense, baiting, and self-play-driven tuning. The direction is set; the path is the [[Development Plan|Development-Plan]].
