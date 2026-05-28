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

## Commander Intent Layers

Every Tactical AI player loads the same high-level intent hierarchy before the
individual rules. These layers describe what the rules are trying to preserve
when local systems compete for the same unit, production budget, or order slot.

1. **Base survival**: repairs, power reserve, construction yard, production,
   economy, radar, and key-building defenses.
2. **Team defense**: pooled perimeter defense, emergency response, weakest
   allied base protection, and mobile reserve.
3. **Team economy**: harvester safety, ore spread, oil capture or repair,
   cash-truck sharing, and resource continuity.
4. **Main attack**: three coordinated 50-unit team attack groups, staging,
   separate lanes, weakest-base targeting, bounded refills, and smaller
   radar-timed pressure attacks when the enemy is expanding, teching,
   power-thin, low-AA, or out of position.
5. **Special operations**: loaded transport insertion, engineer capture, Tanya
   demolition, spy or thief infiltration, and reload cycle.
6. **No-stupid-behavior**: idle, clustered, empty, wrong-target, support-misuse,
   and harvester-combat corrections.
7. **Air and naval capacity**: ten-aircraft strikes, interceptor patrols, spaced
   patrol loops, ship caps, and transport safety.
8. **Explainability**: log which rule or layer won before issuing ordinary
   deterministic OpenRA orders.

## Priority Order

Lower numbers win. When two systems want to handle the same actor or funding
decision, the lower-numbered rule has priority.

| Priority | Rule | Enforcement |
| --- | --- | --- |
| 1 | Building repairs pause unit production before new units are funded. | `BuildingRepairBotModule` scans damaged repairable buildings and implements `IBotRequestPauseUnitProduction`. |
| 2 | Emergency base defense overrides assembly and normal posture. | Tactical posture and team coordination pull eligible responders to the attacked perimeter first. |
| 3 | Detected nuclear or demolition trucks are priority aircraft targets. | Attack-capable aircraft override patrol and strike duties to intercept them. |
| 4 | Harvesters avoid combat areas and spread over safe team-side ore fields. | Harvester routing scores threat, crowding, base distance, and travel distance. |
| 5 | Committed attack groups keep fighting, while individually damaged vehicles or aircraft may repair and trigger double-firepower replacement. | Executing assaults keep refreshed attack orders; damaged vehicles/aircraft below the configured threshold can leave for repair, and eligible replacements are sent toward a 200 percent replacement-power target when available. |
| 6 | Attack groups exclude engineers, harvesters, supply trucks, mobile gap generators, radar jammers, and protected support units, with at most five configured mechanics. | Mission and team assembly selection use rulebook filters and mechanic caps instead of local one-off filters. |
| 7 | Engineers keep guards and prioritize oil or strategic captures outside main attack groups. | Engineer support teams are built separately and follow attacks at a safer distance. |
| 8 | Attack aircraft strike only in same-type groups of ten; otherwise they patrol, and production pushes harder until same-type strike packages exist. | Smaller groups stay on spaced aggressive base-edge patrols; production intent requests `need_air_strike_package` while package count is short, and deliberate strike groups launch at threshold. |
| 9 | Protected support units stay in support/posture roles. | Mechanics, medics, mobile gap generators, radar jammers, supply trucks, and cash-delivery actors are marked protected. |
| 10 | Mobile gap and radar-jam support redistributes every 30 seconds across allied base coverage slots. | Support actors receive deterministic team-wide coverage positions around allied base zones, use configured spacing to avoid clustering, and hold when already covering the assigned slot. |
| 11 | Money crates are collected by configured infantry collectors only. | Crate collection filters reject vehicles and protected support actors. |
| 12 | Team assembly groups launch deliberate assaults at 50 units, but each of the three attack groups may detach smaller pressure attacks on high-value radar timing windows. | Team attacks use proportional launch quotas, launched-actor reservations, bounded 16-18 unit radar pressure detachments, and team-bounded refill quotas while at least five original attackers remain alive. |
| 13 | Unassigned non-attack units defend team bases with 70 percent on the enemy-facing border and 30 percent inside the base. | Team coordination and posture split defenders between perimeter cells and critical-building guard cells. |
| 14 | Naval and attack-air patrols are refreshed continuously. | Combat-capable ships and aircraft receive recurring scan/patrol orders instead of idling. Naval transports ferry tanks across useful water and otherwise hold in safer water. |
| 15 | Combat groups avoid static standoffs: they focus fire visible priority targets without overkill, keep tanks forward, trail AA/support safely, pull damaged vehicles, and keep artillery spaced behind stable targets. | Mission and team order helpers split artillery from screens, issue moving-fire refreshes, assign bounded focus-fire attackers, move tanks to the objective, trail AA/support behind the tank screen, and route damaged units to repair/refit. |
| 16 | Landed Chinooks load mixed Tanya, engineer, and rocket teams for rear-base capture and demolition cycles. | `SpecialMissionsManager` reserves three air transports per player, loads each with two Tanya/commando units, two engineers, and four rocket soldiers, waits for satellite-grade radar before launch, scores rear/flank ingress around known anti-air, unloads behind enemy bases, orders `C4`/capture/rocket escort work, and returns surviving Chinooks to repair and reload. |
| 17 | Five attack aircraft per player are reserved for radar-assisted nuclear/demolition truck interception. | Tactical posture withholds configured interceptors from normal strike packages and assigns them to priority truck contacts. |
| 18 | Naval production is capped by useful water size and transport ships are capped separately. | Unit production computes a deterministic water-size combat ship cap and limits naval transports to three per player in the tactical profile. |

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

Production intent keeps pushing `need_air_strike_package` while the largest
ready same-type aircraft group is below the strike threshold plus interceptor
reserve. Satellite radar opportunities with low anti-air or valuable static
targets add priority through `RadarAnalyzerAirProductionPriorityBonus`.

Aircraft on patrol may override everything for detected nuclear or demolition
trucks. They do not receive individual ordinary target orders against random
vehicles or buildings while waiting for a ten-aircraft strike group.

Chinook-style air transports are capped to three tactical standby transports
per Red Alert tactical player. `SpecialMissionsManager` reserves them away from
ordinary mission, team, and posture assignment, lands them inside the base, and
loads Tanya, engineer, and rocket soldier passengers (`e7`, `e6`, `e3`) for
rear-area capture and demolition missions. Extra unassigned air transports are
ordered to land rather than hover empty.

Special-operations air insertions use flanking waypoints scored against known
anti-air coverage before unloading behind enemy lines. The dedicated Chinook
cycle waits for satellite-grade radar, avoids non-team cargo, launches only full
teams, repeats objective orders after unload, then sends surviving transports to
repair/reload.

## Team Assembly Rules

The team coordinator no longer starts deterministic alternating all-in waves.
Instead, shared assembly points launch only when the team has 50 eligible ground
attack units at the point. Each player contributes a proportional local share so
the team launch remains bounded around the 50-unit rule instead of each player
launching an independent 50-unit army.

Each assembly lane may also detach a smaller 16-18 unit pressure group when the
radar analyzer reports a high-score timing window. These pressure attacks keep
the three-lane structure, use moving-fire orders, and do not replace the 50-unit
main assault threshold.

Launched attack-group actors are reserved from emergency defense pulls. They
keep receiving attack-move orders toward the weakest defended enemy base and do
not retreat. While at least five original members remain alive, team players may
send up to 50 total backup/refill units behind the attack, again using local
team quotas to keep the refill budget bounded.

Protected support units, engineers, spies, harvesters, supply trucks, mobile
gap generators, radar jammers, and air/naval transports do not join the main
attack pool. Configured mechanics may join only up to the five-unit cap.

## Economy Rules

Building repair funding is priority 1. Unit production may pause while damaged
repairable buildings exist.

Harvesters prefer safe team-side ore fields and include local harvester
crowding in their route score, so they spread over nearby ore instead of
circling the same refinery-adjacent patch.

Money crates are collected by configured infantry collectors only. Vehicles are
not assigned crate collection jobs.

## Radar Map Analyzer Rules

`RadarMapAnalyzer` activates only after radar plus satellite-grade explored-map
coverage is available. The Red Alert profile requires 95 percent explored-map
coverage before radar contacts become analyzer input, which matches the intent
that this system starts after GPS/satellite launch rather than ordinary early
radar.

The analyzer is deterministic and in-engine. It does not call an external model
server during gameplay. It converts fair OpenRA visibility, GPS/radar contacts,
and remembered intel into bounded weakness reports for enemy expansions,
teching, low power, low anti-air, armies out of position, and high-value strike
targets.

Mission selection may use those reports to bypass the deliberate 50/20/30
ground attack-mass gate for smaller pressure missions only when the timing score
and path risk are inside configured limits.

## How New Code Must Use The Rulebook

Future Tactical AI changes should update this rulebook first, then route the
affected code through `TacticalRulebook` instead of duplicating local actor
filters. Current integration points include force selection, role
classification, mission selection, team assembly and bounded refills, tactical
posture, radar analysis, aircraft targeting, air and naval transport loading,
neural advisor constraints, repair priority, and harvester routing.
