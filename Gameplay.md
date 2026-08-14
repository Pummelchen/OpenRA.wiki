# Gameplay

What the skilled human player is up against, and how the AI's difficulty is configured.

## The enemy is one army with one brain

In a skirmish against the Supreme Allied Command AI, the opponent is not four separate bots:

- **Coordinated combined arms** — armor pushes with infantry support, air cover, and naval landings timed to arrive together. The AI fights on several fronts at once; a human who fights "one front at a time" loses.
- **Radar-grade map awareness** — the AI sees everything the team has explored and exploits that picture continuously, not in bursts.
- **Adaptive production** — it scouts composition and shifts production to counter it (anti-air against air, anti-armor against armor), pivoting fast by cancelling in-progress orders.
- **Deception** — feints draw forces out of position, baits lure units into ambushes, and the real attack goes where the human was looking away. Whether a deception actually drew a response is measured; ignored deceptions are dropped, effective ones repeated.
- **Special operations** — scarce assets are inserted behind the lines by transport into the least-observed regions; production, power, and tech are the targets.
- **Team-wide defense** — an attack on one ally's base is an attack on the coalition's base; a strategic reserve stays uncommitted to intercept raids and reinforce where it matters.
- **Opponent modeling** — it learns whether the human rushes, turtles, or over-responds to raids, and changes the plan accordingly.

## Structural advantages

- One plan, zero miscommunication — every allied bot acts on the identical plan every round.
- A strategic review every ~15 seconds — the plan tracks the battle as it develops.
- No reaction-time ceiling — the tactical layer reacts at engine tick speed.
- Deterministic reliability — the tactical layer never panics, never forgets, never misclicks.

## Difficulty configuration

Difficulty is not a single knob. Six independent axes are configured in the AI bot's YAML (and legacy single-knob difficulty maps onto them):

| Axis | What it controls |
|---|---|
| Command quality | How demanding the coordinated-attack threshold and reserve policy are |
| Reaction speed | How quickly the bot responds to battlefield changes |
| Micro precision | How early damaged units are pulled back |
| Coordination strength | How tightly the reserve and feints are managed |
| Economic bonus | Fractional hidden income — **0 is a strictly fair game** |
| Intelligence (fog advantage) | How much the bot sees: **0 = fair fog** (default), 2 = enemy structures always visible, 3 = omniscient |

The reference "fair-but-brutal" configuration is extreme command quality and coordination, very high reaction speed and micro precision, a 0% economic bonus, and **fair fog (intelligence 0)**. The AI's default is designed to be **nearly impossible to beat by skilled human players** — not through cheats, but through discipline a human must match: deny scouting, feint back, counter-compose instead of chasing a favorite build, raid its economy, and force its coordination to break. A single human facing a full coalition on an even map is expected to lose far more often than win; lowering the axes scales the AI down for casual play.
