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
4. **Main attack**: three dedicated 50-unit attack groups per Tactical AI
   player, forced staging, separate lanes, radar-selected weakest-base
   targeting, bounded supply streams, and individual repair permission only
   for damaged vehicles or aircraft.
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
| 3 | Detected nuclear or demolition trucks are priority aircraft targets. | `AirOperationsManager` diverts the configured patrolling interceptor count to fair visible or radar/intel truck contacts before normal patrol refreshes. |
| 4 | Harvesters avoid combat areas and spread over safe team-side ore fields. | Harvester routing scores threat, crowding, base distance, and travel distance. |
| 5 | Committed attack groups keep fighting, while individually damaged vehicles or aircraft may repair and trigger replacement flow. | `MissionBoard` and `AttackGroupsManager` refresh attack orders instead of group retreating; damaged vehicles/aircraft below the configured threshold can leave for repair, mission-board attacks send eligible replacements toward a 200 percent replacement-power target, and dedicated attack groups return repaired members to their frozen target. |
| 6 | Attack groups exclude engineers, harvesters, supply trucks, mobile gap generators, radar jammers, and protected support units, with at most five configured mechanics. | `ForceRegistry`, `MissionBoard`, `AttackGroupsManager`, and `TeamCoordinationManager` use rulebook filters and mechanic caps instead of local one-off filters. |
| 7 | Engineers keep guards and prioritize oil or strategic captures outside main attack groups. | Engineer support teams are built separately and follow attacks at a safer distance. |
| 8 | Attack aircraft strike only in same-type groups of ten; otherwise they patrol, and production pushes harder until same-type strike packages exist. | `AirOperationsManager` keeps smaller groups on spaced aggressive figure-eight scans over allied bases, production intent requests `need_air_strike_package` while package count is short, same-type 10-aircraft packages launch only after satellite radar selects a low-exposure weakest-base target, and live radar guidance can detour packages around fresh anti-air/fighter threats. |
| 9 | Protected support units stay in support/posture roles. | Mechanics, medics, mobile gap generators, radar jammers, supply trucks, and cash-delivery actors are marked protected. |
| 10 | Mobile gap and radar-jam support redistributes every 30 seconds across allied base coverage slots. | Support actors receive deterministic team-wide coverage positions around allied base zones, use configured spacing to avoid clustering, and hold when already covering the assigned slot. |
| 11 | Money crates are collected by configured infantry collectors only. | Crate collection filters reject vehicles and protected support actors. |
| 12 | Dedicated attack groups launch deliberate assaults only after 50 assigned units are physically assembled. Assigned units cannot leave the group except for individual repair, and supply troops stream forward after launch. | `AttackGroupsManager` owns up to three groups per Tactical AI player, permanently reserves assigned actors, forces them to assembly points, selects the radar-scored weakest enemy base, launches separate lanes, caps mechanics at five, sends up to 50 supply-stream replacements while originals survive, and uses live radar guidance to spread into a local setup against incoming mobile defenders. |
| 13 | Unassigned non-attack units defend team bases with 70 percent on the enemy-facing border and 30 percent inside the base. | Team coordination and posture split defenders between perimeter cells and critical-building guard cells. |
| 14 | Naval and attack-air patrols are refreshed continuously. | `AirOperationsManager` refreshes attack-aircraft patrol, strike, return, and repair/reload orders; tactical posture refreshes naval scan orders and keeps naval transports in safer water until useful transport work exists. |
| 15 | Combat groups avoid static standoffs: they focus fire visible priority targets without overkill, keep tanks forward, trail AA/support safely, pull damaged vehicles, and keep artillery spaced behind stable targets. | `MissionBoard`, `AttackGroupsManager`, and `TeamCoordinationManager` split artillery from screens, issue moving-fire refreshes, assign bounded focus-fire attackers, move tanks to the objective, trail AA/support behind the tank screen, and route damaged units to repair/refit. |
| 16 | Landed Chinooks load mixed Tanya, engineer, and rocket teams for rear-base capture and demolition cycles. | `SpecialMissionsManager` reserves three air transports per player, loads each with two Tanya/commando units, two engineers, and four rocket soldiers, waits for satellite-grade radar before launch, scores rear/flank ingress around known anti-air, requests live radar detours during ingress/return, unloads behind enemy bases, lets the ground team request live setup guidance, orders `C4`/capture/rocket escort work, and returns surviving Chinooks to repair and reload. |
| 17 | Five attack aircraft per player are reserved for radar-assisted nuclear/demolition truck interception. | `AirOperationsManager` can divert the configured count from base patrol to priority truck contacts, while full same-type strike packages still remain under dedicated air-operation reservation. |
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
emergency response, or dedicated attack-group logic. Engineers and spies are
controlled by special operations and guarded support teams.

## Aircraft Rules

Attack-capable aircraft and helicopters are owned by `AirOperationsManager`.
They stay on spaced aggressive figure-eight patrols across all allied base
zones until a same-type group of ten is available. After satellite radar is
active, the deliberate strike package targets the weakest low-exposure enemy
base using flank/rear/edge ingress points and anti-air exposure scoring.

Production intent keeps pushing `need_air_strike_package` while the largest
ready same-type aircraft group is below the strike threshold plus interceptor
reserve. Satellite radar opportunities with low anti-air or valuable static
targets add priority through `RadarAnalyzerAirProductionPriorityBonus`.

Aircraft on patrol may override everything for detected nuclear or demolition
trucks. Strike packages fly to the assigned base on hold-fire, avoid attacking
unrelated targets during ingress or egress, return over the same path in
reverse, then repair/reload before rejoining patrol. During active strike
phases they request live radar guidance, so fresh anti-air or fighter contacts
can insert a short avoidance waypoint before the package resumes its objective.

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

## Dedicated Attack Group Rules

`AttackGroupsManager` owns the main Red Alert attack groups when
`EnableDedicatedAttackGroups` is enabled. Each Tactical AI player maintains up
to three deterministic assembly points placed forward from its base toward the
enemy team center, with sideways spacing so the groups form separate lanes.

Eligible ground combat units are permanently reserved for one group once
assigned. They are ordered back to the assembly point until 50 live members are
physically present. They cannot be pulled into normal missions, emergency
defense, team defense pooling, or engineer support after assignment.

At launch, the radar analyzer and known enemy-base model select the weakest
defended enemy base. The group keeps receiving attack-move orders toward its
lane and does not retreat. Individually damaged vehicles or aircraft may leave
for repair, then return to the group target after recovery. While at least five
original members remain alive, the manager may send up to 50 supply-stream units
behind the attack.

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
Dedicated attack groups use the same weakness reports for target selection, but
they still wait for their 50-unit physical assembly threshold before launch.
Active dangerous missions can also ask it for live local guidance. The request
includes current actors and an objective cell; the analyzer scans recent
radar/intel contacts around those actors and the route corridor, then returns an
avoidance or ground-setup cell when the threat crosses configured thresholds.
Once launched, attack groups use that guidance to spread tanks, screens,
anti-air, mechanics, and artillery into a better local setup against incoming
mobile defenders.

## How New Code Must Use The Rulebook

Future Tactical AI changes should update this rulebook first, then route the
affected code through `TacticalRulebook` instead of duplicating local actor
filters. Current integration points include force selection, role
classification, mission selection, dedicated attack groups and supply streams,
tactical posture, radar analysis, aircraft targeting, air and naval transport
loading, neural advisor constraints, repair priority, and harvester routing.
