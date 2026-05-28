# Tactical AI

The Tactical AI is a deterministic OpenRA bot module for Red Alert skirmish testing.

## Enable

New Red Alert skirmish games default to the `Tactical AI` bot type because it
is the first bot declared in `mods/ra/rules/ai.yaml`. Existing saved skirmish
settings may still restore their previously selected bot type.

YAML type:

```yaml
Type: tactical
```

Configuration lives in `mods/ra/rules/ai.yaml` under `TacticalCommanderBotModule`.

Direct launch for soak testing:

```sh
./launch-game.sh Game.Mod=ra Launch.Skirmish=<map-uid>
```

`Launch.Skirmish` starts a local skirmish server on the chosen map and applies
the saved Red Alert skirmish settings from the user support directory.

## Profiles

Doctrine profiles:

- `balanced`
- `aggressive`
- `defensive`
- `raider`
- `airpower`
- `naval`
- `ambush`

Difficulty profiles:

- `easy`
- `normal`
- `hard`
- `expert`
- `university_demo`

Difficulty changes reaction delay, mission budget, intel threshold, retreat discipline, support-power precision, and risk tolerance. It does not grant hidden information by default.

## Logging

The tactical Red Alert test profile enables debug logging with `LoggingEnabled: true`. Logs use OpenRA's normal debug log channel and begin with `TacticalAI`.

Useful scripts:

```sh
python3 tools/tactical-ai/summarize_match.py openra.log
python3 tools/tactical-ai/export_logs.py openra.log tactical.jsonl
python3 tools/tactical-ai/generate_aar_prompt.py openra.log
python3 tools/tactical-ai/map_annotation_report.py openra.log
python3 tools/tactical-ai/adaptive_trainer.py --watch --backend auto --directory tactical-ai-training --player Multi0
python3 tools/tactical-ai/adaptive_trainer.py --self-test --backend all --memory-budget-mb 1024 --epochs 1
python3 tools/tactical-ai/run_skirmish_benchmark.py --dry-run --map 5cf5305b4be09af11bf060636b06c3974edc118b
```

External model servers are not used by the Tactical AI runtime.

## Radar Map Analyzer

`RadarMapAnalyzer` activates only after radar plus satellite-grade explored-map
coverage is available (`RadarAnalyzerMinimumExploredMapPercent`, 95 percent in
the Red Alert profile). It uses deterministic OpenRA state, not an external
vision/model call, and reports only bounded tactical opportunities: expansions,
teching, low power, low anti-air, armies out of position, and high-value strike
targets.

The mission board can use those reports to select smaller pressure missions
when the timing score and path risk are inside configured limits. Dedicated
attack groups use the same radar weakness reports for weakest-base target
selection, but they do not detach early: each main group launches only after its
50 assigned units are physically staged.

The same controller also answers live mission guidance requests while dangerous
phases are active. Chinook insertions, air-strike packages, and launched attack
groups provide their current actors and objective cell; `RadarMapAnalyzer`
scans recent radar/intel contacts around the actors plus the route corridor,
then returns a short-lived avoidance or setup cell. Air missions use this for
anti-air/fighter avoidance, while ground teams use it to spread and hold a
better tactical setup against incoming mobile defenders.

## Replay Safety

The Tactical AI issues only normal OpenRA orders. It does not directly mutate world state. It avoids wall-clock time, live model calls, and hidden enemy information unless an explicit debug flag is enabled.

## Playbooks

Phase 13 provides built-in default playbooks and an optional validated YAML
`Playbooks` block under `TacticalCommanderBotModule`. Use it to tune doctrine
tags, map features, mission phases, abort/success conditions, role filters,
utility labels, and fallback mission while keeping mission execution
deterministic.

## Tactical Neural Networks

Each tactical bot/player owns an independent deterministic neural coordinator:

- a multilayer LSTM-style recurrent network for whole-plan tempo, defense,
  recon, raid, air, naval, and ambush bias
- an attention-style network for contact focus, role priorities, and per-unit
  instruction labels
- a spatial graph network for route risk, staging, fallback, chokepoints,
  landing zones, naval lanes, and local unit-threat relationships
- a deterministic online OpenRA learner that updates bounded mission and role
  bias every few minutes from fair in-game telemetry

The mission board consumes the combined network directive as a bounded utility
bias. Unit selectors use the per-unit instruction priorities while still
issuing only normal OpenRA orders.

These models are trained and guided only by OpenRA match state, maps, rules,
logs, and synthetic game heuristics. They do not ingest real-world combat
manuals, radar feeds, surveillance data, or operational military procedures.

## State Ownership

Every Tactical AI player owns a separate `TacticalAIState`. There is no shared
mutable tactical state between computer players. Abstract doctrine-inspired
tactical information is split across the per-player `WorldModel`, `IntelMap`,
`TerrainGraph`, `ForceRegistry`, `MissionBoard`, `ProductionIntent`, and
`TacticalNeuralCoordinator`. Unit-level role knowledge and current tactical
assignment live in `ForceRegistry`; whole-plan mission state lives in
`MissionBoard`.

## Rulebook

Unit and building priorities that must not be lost across future updates are
centralized in [Tactical AI Rulebook](Tactical-AI-Rulebook). The rulebook is
loaded per bot through `TacticalAIState`, then consumed by force selection,
mission selection, dedicated attack groups, radar analysis, posture patrols,
aircraft targeting, harvester routing, building repair priority, air and naval
transport loading, supply-stream quotas, and the three deterministic neural
advisors.

## Resource Budgeting

`TacticalAIResourceBudget` automatically scales Tactical AI work when many
tactical computer players are active. It is deterministic and per-player; it
does not use shared mutable static counters. At higher load it increases
high-level think, mission, neural, support-power, logging, and adaptive-training
intervals, reduces spatial graph contacts/passes, suppresses demo annotation
export, and prevents per-player Python trainer process launches.

Each deterministic model advisor has a configurable soft RAM budget. Red Alert
uses `NeuralModelSoftMemoryBudgetMB: 1024` for each of the three in-engine
advisor instances owned by a Tactical AI player. This is a planning envelope,
not an OS hard kill limit; the C# models are intentionally much smaller. The
budget tracks aggregate planned model memory and applies high-load throttles
when the configured soft pool would be exceeded.

The Red Alert profile is configured so 10 tactical computer players run in the
`High` tier: the three in-engine models remain active, but graph contact count,
message passing, logs, and adaptive trainer work are capped for normal gameplay
on machines such as an Apple M3 MacBook Pro with 24 GB RAM.

## Adaptive Training

Two training paths exist:

- deterministic in-engine online training, enabled for Tactical AI and
  replay-safe because it uses fixed-point integer updates from fair OpenRA
  telemetry
- optional Python PyTorch/TensorFlow adaptive training, intended for skirmish
  demo/tuning runs and kept in `Shadow` mode by default for replay safety

`Live` external adaptive mode can apply imported trainer feedback as bounded
mission, role, and unit bias, but it is not replay-deterministic.

The Python trainer includes a deterministic self-test that exercises PyTorch,
TensorFlow, and heuristic fallback paths when available, writes a temporary
directive, and verifies mission/role coverage against the current in-engine
mission surface.

## Production Intent

Tactical production intent is integrated with both existing production systems.
Unit requests go through `IBotRequestUnitProduction`; structure requests go
through `IBotRequestBuildingProduction` on `BaseBuilderBotModule`. The Tactical
AI filters requests against currently buildable queue items first, then the
normal builders enforce cash, queue availability, actor limits, actor delays,
power checks, placement, and ordinary OpenRA orders.

The Red Alert tactical skirmish profile uses its own `UnitBuilderBotModule`
configuration instead of sharing the normal AI builder weights. Infantry remains
available for scouting, anti-air, capture, infiltration, and support, but the
default budget is biased toward vehicles from the start: heavy tanks, mammoth
tanks where legal, Tesla/chrono/MAD tanks where legal, artillery, V2 launchers,
and supporting vehicles. `HeavyVehicleProductionActorTypes` preserves the
preferred deterministic order used when tactical intent asks for tanks,
artillery, mobile reserve, or core combat mass.

Key-building defense is part of production intent. The Red Alert tactical
profile separately requests close anti-air, bunker/land-defense, and sparse
wall/fence hardening for construction yards, production, economy, power, radar,
tech, and superweapon structures. These local guards do not count toward the
outer-perimeter defense budget. LSTM, attention, spatial-graph, and adaptive
base-defense mission bias can raise or lower the priority of these requests,
while the normal builders still enforce legality and placement.

The tactical profile also requests resilient infrastructure. It maintains a
25 percent generated-power reserve above current base drain, then starts the
late-game redundancy push before the 15-minute target so the base can reach at
least three radars, three weapon factories, three infantry-production
buildings, and three construction yards through MCV production. Faction-legal
airfields, helipads, and naval yards are requested up to five each, with naval
redundancy gated by naval-relevant maps or existing naval production. Scattered
bunker demand protects against paratroopers while still using normal tactical
defense placement.

## Defensive Posture And Assault Gate

The Red Alert tactical profile keeps unassigned forces active while it builds a
major attack group. Unassigned attack-capable aircraft are grouped by actor
type and, every 250 ticks, receive a refreshed perimeter-loop waypoint around
the current allied base footprint. The loop is recalculated from live team
buildings, so it adjusts as bases expand, shrink, or lose structures; transport
aircraft are excluded until assigned to insertion work. Naval combat units form
mixed-type patrol groups, with up to five ships of each actor type per group,
and receive recurring shore/sea scan or support orders instead of holding one
idle water cell. Naval transports are excluded from those combat patrols, capped
to three per player, and either ferry tanks across useful water or wait in safer
water away from shore.
Ground combat units form a base perimeter with most units posted toward the
highest known enemy danger axis and the remaining units guarding construction,
production, economy, power, radar, tech, and defense buildings. Cheap scout
soldiers are sent in deterministic radial sweeps to map edges to reveal terrain
faster. Attack-capable aircraft remain aggressive while patrolling allied base
loops, but switch to hold-fire discipline once assigned to a strike ingress.

Dedicated attack groups no longer run alternating timed all-in waves.
`AttackGroupsManager` keeps up to three persistent groups per Tactical AI player
and launches only when one group has 50 eligible ground attack units at its
assembly point. Those launched units are reserved from defensive pulls, attack
the weakest radar-scored enemy base without retreating, and receive a bounded
supply stream of up to 50 additional units while at least five original
attackers remain alive. Mechanics are capped at five in each launched group.

Most offensive enemy-base operations are gated by force mass: at least 50
available ground combat units, including 20 configured tank-role units and 30
supporting units, must be ready before raids, assaults, support actions,
amphibious attacks, or counterattacks start. Reconnaissance, defensive posture,
deliberate 10-aircraft same-type `AirStrike` packages, and high-score
radar-timed pressure missions remain allowed below that ground-force threshold.

Artillery and V2-style siege units use stricter fire discipline than the mobile
screen. Tactical AI assigns them to static buildings, defenses, production,
tech, currently stationary visible units, or stable high-density combat areas.
When a mission target is a mobile economy unit such as a harvester, artillery is
kept on hold-fire and moved to a support cell instead of wasting long reloads on
a moving target.

Harvester control now has a tactical safety layer separate from combat
missions. The tactical Red Alert harvester module prefers ore patches near
own/allied bases, avoids visible enemy combat zones, and spreads harvesters
across nearby safe resource cells instead of repeatedly stacking them around one
ore patch. Harvesters remain excluded from combat missions and return to docks
when attacked.

Attack aircraft are owned by a dedicated Air Operations controller. Aircraft
waiting for the ten-plane same-type threshold fly aggressive, spaced
figure-eight scans over every live allied base zone instead of hovering or
clumping. A detected nuclear/demolition truck can still divert the configured
interceptor count from patrol, but ordinary mission-board air strikes and
base-wide alerts do not steal aircraft from the controller.

Damaged vehicles and aircraft can leave active missions once they fall to the
configured health threshold, currently 50 percent. They are ordered to repair,
resupply, return to base, or fall back. The attack group itself keeps fighting:
the mission board sends replacements toward the combat zone with a configured
replacement target of 200 percent of the departing unit combat power, while
dedicated attack groups keep repaired members reserved and send them back to
their frozen target.

Dedicated attack groups are controlled by `AttackGroupsManager` when enabled.
Each Tactical AI player owns up to three persistent 50-unit ground groups.
Assignment is permanent, units are forced to the group assembly point until the
50-unit threshold is physically present, the radar analyzer selects the weakest
enemy base target, and post-launch supply batches follow the attack instead of
pulling the group home. During the dangerous approach, launched groups request
live radar guidance; if mobile defenders are closing near the group or route,
tanks/screens/AA/mechanics and artillery spread into a local setup instead of
walking into the enemy line in one clump.

Chinook-style air transports are treated as logistics assets, not empty attack
units. The dedicated Special Missions controller keeps up to three air
transports reserved per player, fills each with two Tanya/commando units, two
engineers, and four rocket soldiers, and keeps damaged transports in the
repair/refit flow. Special Mission transports wait until full, use
low-exposure routes around known anti-air and radar/intel contacts, unload
behind enemy lines, give Tanya `C4`, engineer `CaptureActor`/repair, and rocket
escort orders, then return to base for repair and reload instead of loitering in
the combat zone. During ingress, return, and post-unload objective work, the
mission requests live radar guidance so the Chinook can detour around new
air-defense contacts and the Tanya/engineer/rocket team can form a guarded setup
before continuing capture or demolition.

Engineer operations now include oil-field work. Guarded engineer teams can
capture visible oil assets and repair damaged allied oil fields when possible.
Oil assets are included in key-building defense demand so captured fields can
receive land/air defense coverage through normal base-builder placement.

Mobile ground attackers receive periodic moving-fire refresh orders during
assault, raid, counterattack, and coordinated team-attack execution.
Non-artillery units keep advancing through the combat area on alternating slight
angles, while artillery remains governed by static-target and stable-area fire
discipline. This reduces long static stand-offs where both sides stop and trade
shots in place.

Direct air strikes are separate from scouting flights. They require at least 10
ready attack aircraft of the same actor type before the Tactical AI approves the
package. After satellite-grade radar coverage exists, Air Operations asks the
radar report for the least protected enemy base, scores the target against local
anti-air and route exposure, then flies flank/rear/edge waypoints around known
air defenses using the configured security margin. The wing stays on hold-fire
during ingress and egress, requests live radar guidance for fresh anti-air or
fighter contacts, attacks only after reaching the final approach, returns over
the same path in reverse, repairs/reloads at home, and then goes back to patrol
until the next 10-aircraft cycle is ready.

Static base construction now uses the same tactical posture idea. Key buildings
receive local air and land defenses inside the base, then perimeter defenses are
placed with roughly 60 percent of new coverage biased toward the currently most
dangerous visible/remembered enemy axis and the rest spread across weaker
sectors. When an expanded base leaves defense buildings neither guarding a key
building nor contributing to the outer perimeter, the builder can sell one at a
time while the base is not under visible attack to recover cash and power.
Walls, fences, and sandbags are requested only as sparse hardening near suitable
key buildings and avoid factory, refinery, and naval-production flow cells.
The Red Alert rules extend defense and wall adjacency for skirmish so tactical
bots and human players can place remote defense clusters beyond the compact
base footprint. Tactical AI uses those clusters as controlled forward defense
points rather than as a replacement for key-building protection, and the final
bot placement resolver now validates those tactical remote cells instead of
dropping them at order resolution.
Tactical MCVs use the constrained MCV manager instead of the normal expansion
manager, so construction vehicles deploy near the main base rather than driving
to remote map-wide expansion targets.

## Team Coordination And Attack Groups

`AttackGroupsManager` owns the main Red Alert attack groups when
`EnableDedicatedAttackGroups` is enabled. Each Tactical AI player keeps up to
three deterministic assembly points placed forward from its base toward the
enemy team center, with sideways spacing so the groups form separate lanes.

Ground mobile units that are not harvesters, MCVs, aircraft, ships, cash
trucks, mine layers, engineers, or spies/thieves can be permanently reserved for
one of these dedicated groups. Once assigned, they cannot be used by normal
missions, emergency defense, team defense pooling, or engineer support. They are
ordered back to the assembly point until 50 live members are physically present.
At launch, the radar analyzer and known enemy-base model select the weakest
defended enemy base; the group keeps attacking that lane, with only individually
damaged vehicles or aircraft allowed to leave for repair. Repaired members
return to the group target, and new supply batches follow while enough original
attackers survive.

Protected engineer support teams are reserved outside this attack pool. Up to
six local teams are formed around one engineer, rifle guards, rocket guards, and
two to three Tanya/commando-style guards; full teams trail the active dedicated
attack target at a safe distance and attempt normal `CaptureActor` or `C4`
orders only against visible suitable buildings near the target. Incomplete or
extra teams hold inside base reserve until they reach full size.

Team defense pooling is enabled by default for Tactical AI allies. Each player
reserves a configured share of its eligible ground combat force for allied base
perimeters after dedicated attack-group reservations are honored. The Red
Alert profile reserves 50 percent locally, distributes pooled defenders across
all allied base perimeters, and gives the weakest allied base a 20 percent
extra quota weight.

Team emergency defense has priority over assembly and normal defense quotas. If
a team-base section is attacked or visible enemy combat appears near an allied
base, each Tactical AI scans outward from the attack cell until the nearest
selected allied mobile response force reaches 25 units or the maximum scan
radius is reached. Each player orders its own selected responders to the threat,
excluding construction vehicles, harvesters, buildings, and cash trucks. When
the threat is no longer visible for the quiet interval, those responders are
released back into the normal attack pools and perimeter-defense quotas.

Cash-truck sharing is enabled for team games. The richest Tactical AI teammate
orders available `truk` actors to deliver cash to the poorest allied economy
when the team cash/resource gap is large enough. This uses the normal
`DeliverCash` order and does not directly mutate player resources.

When an enemy attacks the base or perimeter, Tactical AI raises a base-wide
alert. In-base mobile tactical units, aircraft, naval combat units near the
base, specialists, and repair/support units receive normal stance and movement
orders toward the threat so they do not sit idle while the base is under attack.
Emergency perimeter support may use paratroopers or airstrike-style powers;
superweapons are explicitly excluded from this alert response.
Attack notifications also update the defense-construction focus when a building
or base/perimeter section is hit, so the next tactical static defenses are
biased toward the attacked sector.

The tactical profile also keeps a side reserve for a surprise assault. It
accumulates 25 configured tank-role units and 20 rocket soldiers, parks them at
a side staging area away from the main defense axis, and commits them as a
direct `SurpriseAssault` once complete. The group is put into attack-anything
stance before moving and retreats only on the same visible superior-defense
guardrail used by committed major assaults.

## Special Operations

Specialist units are modeled as ordinary OpenRA game roles. Tanya is classified
as commando/special forces, engineers as capture specialists, and spies/thieves
as infiltrators. The Red Alert tactical profile now has a dedicated Special
Missions controller for Chinook insertion cycles and still lets the mission
board use landing craft or APCs for smaller capture/infiltration plans.
Production intent raises exact shortfall demands for the three-Chinook package:
air transports, Tanya/commando units, engineers, and rocket soldiers.

Engineers that are walking or standing on the map receive continuous close
guards outside the normal perimeter budget: one configured rifle soldier and
one configured rocket soldier if those infantry are available. These escorts
use normal aggressive stance and movement orders, are reserved away from scout
and perimeter posture tasks, and production intent requests missing guard
infantry until the live engineer count is covered.

`EngineerCapture` missions are allowed below the 50-unit enemy-base assault
gate because they are small infiltration/capture attempts rather than main-base
attacks. The mission board chooses high-value production, tech, economy, power,
radar, and construction targets from fair intel, selects a rear/flank insertion
cell, and rejects the mission if known target guards, air-defense exposure, or
naval-route threat exceed the configured limits.

Execution uses only normal orders. Specialists board with `EnterTransport`,
transports move to the selected insertion area, cargo unloads with `Unload`, and
the team executes `C4`, `CaptureActor`, or `Infiltrate` depending on unit role.
If the objective becomes too heavily defended, the mission aborts into
retreat/refit.

Team-coordinated engineer support is separate from transport insertion.
Engineers do not join the 50-unit ground attack pool. Instead, when a team
assembly attack has launched, full protected engineer support teams trail the
main force by the configured distance, keep their guards in attack-anything
stance, and only move in for capture or demolition when the visible local threat
stays within the configured limit. This keeps engineers available for capture
work without making them part of the main assault body.

## Special Utility Units

Red Alert tactical skirmish production now includes the practical military
special units already present in OpenRA rules: Tanya, engineers, spies, thieves,
medics, mechanics, minelayers, mobile gap generators, radar jammers, demo
trucks, chrono tanks, MAD tanks, and transports where faction prerequisites
allow them. The normal production queues still enforce faction, tech, map, and
unit-limit legality.

Mobile gap generators and radar jammers are protected support actors. They are
kept out of attack groups and reassigned every 30 seconds into deterministic
team-wide coverage slots over allied base zones, so available shadow/jamming
coverage spreads across the friendly base network instead of clustering.

`MinelayerBotModule@tactical` is enabled for the Tactical AI profile. Minelayers
are produced through normal vehicle production, move out through the existing
minelayer bot module, and lay minefields outside the base while respecting
enemy/allied avoidance filters.

## Production Notes

Milestones 1-5 are implemented as deterministic in-engine systems with
practical mission executors. Mission selection uses scored proposals with
doctrine, difficulty, playbook, readiness, risk, and stale-intel inputs. Land,
naval, and air forces are kept in separate readiness pools so tactical missions
do not consume the wrong role class.

For production validation, run `run_skirmish_benchmark.py` across the target
map pool, inspect `summary.json`/`summary.md`, and then run replay and AAR
analysis passes. Tune the YAML playbooks from the generated logs.
