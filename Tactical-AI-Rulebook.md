# Tactical AI Rulebook

The Tactical AI rulebook is the durable source of truth for unit and building
priorities in Red Alert skirmish AI. It exists so later changes cannot
accidentally reintroduce old behaviors such as harvesters clustering at one ore
plant, mechanics joining attack blobs, aircraft trickling into enemy bases, or
building repairs losing funding priority to new units.

Runtime source:
`OpenRA.Mods.Common/Traits/BotModules/TacticalAI/TacticalRulebook.cs`

Configuration source:
`mods/ra/rules/ai.yaml`

The rulebook is loaded independently for every Tactical AI player through
`TacticalAIState.Rulebook`. It is deterministic and in-engine; SQLite and JSONL
logs may report rulebook decisions, but live gameplay decisions do not depend on
external databases or model servers.

## Priority Order

Lower numbers win. When two systems want to handle the same actor or funding
decision, the lower-numbered rule has priority.

| Priority | Rule | Enforcement |
| --- | --- | --- |
| 1 | Building repairs pause unit production before new units are funded. | `BuildingRepairBotModule` scans damaged repairable buildings and implements `IBotRequestPauseUnitProduction`. |
| 2 | Emergency base defense overrides assembly and normal posture. | Tactical posture and team coordination pull eligible responders to the attacked perimeter first. |
| 3 | Detected nuclear or demolition trucks are priority aircraft targets. | Attack-capable aircraft override patrol and strike duties to intercept them. |
| 4 | Harvesters avoid combat areas and spread over safe team-side ore fields. | Harvester routing scores threat, crowding, base distance, and travel distance. |
| 5 | Committed attack groups do not retreat once launched. | Executing assaults keep refreshed attack orders and receive refills while original attackers survive. |
| 6 | Attack groups exclude engineers, harvesters, mechanics, supply trucks, mobile gap generators, radar jammers, and repair/support units. | Mission and team assembly selection use rulebook filters instead of local one-off filters. |
| 7 | Engineers keep guards and prioritize oil or strategic captures outside main attack groups. | Engineer support teams are built separately and follow attacks at a safer distance. |
| 8 | Attack aircraft strike only in same-type groups of ten; otherwise they patrol. | Smaller groups stay on spaced aggressive base-edge patrols. |
| 9 | Protected support units stay in support/posture roles. | Mechanics, medics, mobile gap generators, radar jammers, supply trucks, and cash-delivery actors are marked protected. |
| 10 | Mobile gap and radar-jam support spreads across friendly bases. | Support actors receive recurring coverage positions around allied base zones. |
| 11 | Money crates are collected by configured infantry collectors only. | Crate collection filters reject vehicles and protected support actors. |
| 12 | Team assembly groups launch at threshold and receive refills while originals survive. | Team attacks launch at 25 units and receive refills while at least five original attackers remain alive. |
| 13 | Static defenses are biased toward the enemy-facing base edge. | The tactical Red Alert profile uses a 70 percent strong-side defense target. |
| 14 | Naval and attack-air patrols are refreshed continuously. | Combat-capable ships and aircraft receive recurring scan/patrol orders instead of idling. |
| 15 | Artillery prefers static targets or stable combat areas. | Order helpers avoid wasting siege fire on fast moving targets such as harvesters. |
| 16 | Timed team all-in waves alternate teams and keep feeding new combat production to the active rear-base target. | Team coordination opens a deterministic team window every 10 minutes, commits eligible combat units, and recruits new attack units for the next 5 minutes. |

## Protected Unit Rules

Protected support actors are never valid main-attack-group members. Current Red
Alert protected actor ids include:

- `medi`, `mech`: support and repair roles
- `mgg`, `mrj`: mobile gap and radar-jam coverage
- `truk`: supply/cash-delivery role
- any actor with `DeliversCash`
- any actor configured as a repair support actor

Harvesters are controlled by the harvester safety layer, not by assault,
emergency response, or team assembly logic. Engineers and spies are controlled
by special operations and guarded support teams.

## Aircraft Rules

Attack-capable aircraft and helicopters stay on spaced aggressive patrol loops
around allied base edges until a same-type group of ten is available. A
deliberate strike group then targets the weakest defended enemy base using
flanking ingress points and anti-air exposure scoring.

Aircraft on patrol may override everything for detected nuclear or demolition
trucks. They do not receive individual ordinary target orders against random
vehicles or buildings while waiting for a ten-aircraft strike group.

Chinook-style air transports are capped to three tactical standby transports
per Red Alert tactical player. They land inside the base and load Tanya,
engineer, and rocket soldier passengers (`e7`, `e6`, `e3`) for rear-area
capture and demolition missions. Extra unassigned air transports are ordered to
land rather than hover empty.

Special-operations air insertions use flanking waypoints scored against known
anti-air coverage before unloading behind enemy lines.

## Timed Team All-In Rules

The team coordinator starts a deterministic all-in clock after the first 10
minutes. One team owns each 10-minute window; the next window rotates to the
next team. During its five-minute reinforcement period, each tactical computer
player on that team commits eligible infantry, vehicles, aircraft, and naval
combat units toward a terrain point behind the farthest enemy base. Newly
produced combat units join the same target while the reinforcement period is
open.

Protected support units, engineers, spies, harvesters, repair units, and air or
naval transports do not join this all-in pool. Once committed, all-in attackers
keep receiving aggressive orders and are only removed from the wave when they
die.

## Economy Rules

Building repair funding is priority 1. Unit production may pause while damaged
repairable buildings exist.

Harvesters prefer safe team-side ore fields and include local harvester
crowding in their route score, so they spread over nearby ore instead of
circling the same refinery-adjacent patch.

Money crates are collected by configured infantry collectors only. Vehicles are
not assigned crate collection jobs.

## How New Code Must Use The Rulebook

Future Tactical AI changes should update this rulebook first, then route the
affected code through `TacticalRulebook` instead of duplicating local actor
filters. Current integration points include force selection, role
classification, mission selection, team assembly and refills, tactical posture,
aircraft targeting, air transport standby loading, timed team all-in waves,
neural advisor constraints, repair priority, and harvester routing.
