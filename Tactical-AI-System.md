# Tactical AI System

This fork adds a deterministic Tactical AI system for Command & Conquer: Red Alert skirmish games. The goal is to make computer players behave less like simple unit blobs and more like RTS commanders that scout, defend, stage attacks, preserve important forces, coordinate team attacks, and use special units with purpose.

The system is game-only tactical logic. It translates abstract doctrine-inspired ideas into OpenRA mechanics and issues only normal OpenRA game orders. It does not implement real-world targeting, surveillance, weapon guidance, or operational military software.

## Status

- Red Alert skirmish defaults to the `Tactical AI` bot profile in this fork.
- The Tactical AI is implemented as OpenRA C# bot modules, not as an engine rewrite.
- Each computer player owns its own independent `TacticalAIState`.
- The AI remains deterministic by default for replay and regression safety.
- External live LLM control was removed. Runtime advice comes from deterministic in-engine advisors and bounded in-game telemetry.
- Validation has been run with `make all`, `make check`, and full `make test` map/rules validation.

## What Changed Compared To Default OpenRA AI

Default OpenRA skirmish AI is mostly module-driven around production, base building, support powers, and `SquadManagerBotModule`. Ground squads tend to form threshold-based attack groups, then attack-move toward reachable enemies. This works, but it often creates predictable "blob attacks", weak scouting, weak reserve behavior, limited retreat/refit logic, and little team-level coordination.

The Tactical AI keeps OpenRA's normal production and base-building systems, but adds a tactical command layer on top:

| Area | Default OpenRA AI | Tactical AI Fork |
| --- | --- | --- |
| Combat grouping | Builds attack squads mostly by available unit count | Groups by role, mission, reserve needs, artillery support, air/naval separation, and team assembly |
| Scouting | Limited explicit scouting before major attacks | Cheap units perform radial scouting and recon refreshes stale enemy-base intel |
| Major attacks | Can send broad idle blobs | Enemy-base attacks are gated by force mass, staging, role mix, and visible threat checks |
| Defense | Reactive protection squads | Base perimeter posture, critical-building guards, base-wide alert response, pooled allied defense |
| Retreat/refit | Limited flee behavior | Mission-aware retreat/refit when force health or critical roles fail |
| Artillery | Can waste shots into moving targets | Fire discipline: static targets, stationary visible units, or dense/stable combat areas only |
| Air power | Air squads act separately | Aircraft patrol allied base perimeters in spaced hold-fire loops, ignore infantry, intercept nuclear/demolition trucks immediately, and form 10 same-type flanking strike packages against the weakest defended enemy base |
| Naval units | Naval squads can idle or act separately | Combat ships patrol/scan in mixed groups; transports wait safely until assigned |
| Special units | Mostly normal unit behavior | Engineers, spies, thieves, Tanya/commandos, transports, and guards form special-operation teams |
| Harvesters | Can cluster around one patch and wander into danger | Tactical harvesters prefer safe ore near team bases, spread across available patches, avoid visible combat zones, and stay out of combat tasks |
| Repair/refit | Damaged assets often stay with the blob | Damaged vehicles and aircraft peel off at the configured threshold and the mission board refills with comparable firepower |
| Team play | Allied AIs mostly operate independently | Allied Tactical AIs share assembly points, pooled defense quotas, emergency response, and cash-truck sharing |
| Production intent | YAML production weights dominate | Tactical demand requests more vehicles, heavy tanks, artillery, redundancy, anti-air, key defenses, air/naval production |
| Explainability | Limited tactical reasoning output | AAR/debug logging records mission proposals, decisions, unit assignments, orders, and outcomes |

## Core Architecture

The Tactical AI extends the existing `ModularBot` architecture. It does not rewrite the engine or mutate world state directly.

Main runtime pieces:

- `TacticalCommanderBotModule`
- `TacticalAIState`
- `WorldModel`
- `IntelMap`
- `EnemyBaseModel`
- `TerrainGraph`
- `ForceRegistry`
- `RadarMapAnalyzer`
- `SpecialMissionsManager`
- `MissionBoard`
- `ProductionIntent`
- `TacticalPostureManager`
- `TeamCoordinationManager`
- `TacticalSupportPowerCoordinator`
- `TacticalAARLogger`

The high-level loop is:

1. Observe fair game state.
2. Update world model, intel contacts, and threat/opportunity summaries.
3. Classify own units by tactical role.
4. Generate mission proposals.
5. Score missions with utility logic and bounded advisor bias.
6. Assign suitable units.
7. Issue normal OpenRA orders.
8. Log the decision and outcome.

## Deterministic Tactical Advisors

Each Tactical AI player owns three deterministic in-engine advisor models:

- LSTM-style advisor: whole-plan tempo, pressure, defense, recon, raid, air, naval, and ambush bias.
- Attention-style advisor: target/contact focus, role priority, and per-unit instruction labels.
- Spatial graph advisor: route risk, staging/fallback cells, chokepoints, landing zones, naval lanes, and local unit-threat relationships.

These advisors are intentionally bounded. They bias mission utility and unit selection, but the `MissionBoard` and OpenRA order validation still decide what can actually happen. They do not call external models during deterministic gameplay.

## Resource Management

The AI includes `TacticalAIResourceBudget` so large skirmishes with many computer players do not overload a machine such as an Apple M3 MacBook Pro with 24 GB RAM.

Resource behavior:

- Three advisor instances remain available per Tactical AI player.
- Each model has a configurable soft memory planning budget around 1 GB.
- High player counts increase think intervals and cap expensive graph/adaptive work.
- Logging, annotation, and adaptive training work are reduced under load.
- The budget is deterministic and per-player; it does not use shared mutable tactical state.

## Mission System

The mission board supports a growing set of tactical missions:

- Recon
- Base defense
- Combined-arms assault
- Retreat/refit
- Harvester and economy raids
- Power/production pressure
- Air strike
- Naval control
- Amphibious/special insertion
- Chokepoint/ambush/hold behavior
- Counterattack
- Surprise assault
- Engineer/support capture teams

Missions move through explicit lifecycle states such as proposed, approved, assembling, staging, executing, retreating, complete, failed, or aborted.

## Force And Unit Behavior

The AI classifies units into roles such as scout, infantry screen, tank, anti-armor, artillery, anti-air, aircraft, naval combat, transport, engineer, infiltrator, special forces, harvester, repair, reserve, and raider.

Important behavior changes:

- Engineers are excluded from main 50-unit attack pools.
- Engineer teams require guards: rifle, rocket, and Tanya/commando support.
- Attack groups require Tanya/commando escorts when configured.
- Guarded engineers can capture visible oil assets and repair damaged allied oil fields when possible; captured oil is treated as a key asset for defense demand.
- Artillery no longer leads assaults and no longer wastes shots on moving harvesters.
- Cheap soldiers can scout outward in deterministic radial sweeps.
- Aircraft patrol team bases in spaced hold-fire loops while waiting for
  assignments. They attack only selected high-value vehicles/buildings, ignore
  walking infantry, and immediately prioritize detected nuclear/demolition
  trucks. Ten same-type attack aircraft can form a focused strike package that
  flies flanking/rear waypoints around known anti-air and ignores distractions
  until the final target order. These packages are allowed through the mission
  capacity gate so air pressure is not blocked by unrelated strategic ground
  missions.
- Damaged vehicles and aircraft may leave active missions at 50 percent health,
  return to repair/refit, and trigger deterministic replacement selection
  toward 200 percent of the departing combat power when eligible units exist.
- Chinook-style air transports are reserved by `SpecialMissionsManager`, loaded
  with fixed Tanya/engineer/rocket packages, routed through satellite-radar
  anti-air scoring, unloaded behind enemy bases, then returned for repair and
  reload.
- Mobile ground attackers receive periodic moving-fire refresh orders during
  assaults, raids, counterattacks, and coordinated team launches so they keep
  advancing through combat instead of stopping in static stand-offs.
- Ships move and scan instead of sitting in one water cell.
- Naval transports remain safer and separate unless assigned to insertion work.

## Base Defense And Construction

The Tactical AI keeps a stronger defensive posture than default OpenRA AI:

- Ground units form a live base perimeter.
- Most defenders face the most dangerous known enemy direction.
- Remaining defenders guard construction yards, production, economy, power, radar, tech, and defense assets.
- A base-wide alert pulls available in-base tactical troops to an attacked perimeter section.
- Team defense pools allied defenders and adds extra coverage around the weakest allied base.
- Key buildings request close anti-air and land defenses.
- Perimeter defenses bias toward the current danger axis.
- Remote tactical defense clusters are validated through the bot placement
  path, so forward defense cells selected by the base builder survive final
  order resolution.
- Obsolete inner defenses can be sold when they no longer guard key assets or the perimeter.
- Power generation aims for a reserve above current drain.
- Late-game redundancy requests more radars, factories, barracks, construction yards, airfields, helipads, and naval yards when legal.

## Team Coordination

Allied Tactical AI players coordinate instead of launching independent attacks by default.

Team behavior:

- The Red Alert tactical profile keeps three shared attack restock points active by default.
- Assembly points are placed about 25 percent from the team base center toward enemy bases.
- Local attack pools launch when at least 50 team ground units are assembled at their point.
- Each launched pool uses its own lateral attack lane around the weakest enemy base so the three pools do not collapse into one center combat zone.
- After launch, the same assembly point remains a restock queue, waits for the launched wave to clear below half strength near the point, and then fills back to 50 for the next wave.
- Tanya/commando escorts are included when available; a shortage is logged instead of blocking a fully stocked 50-unit pool after hard fights.
- Team-launched attack groups also receive moving-fire refresh orders, with
  artillery kept under the same static-target discipline as local missions.
- Emergency defense overrides assembly and pulls at least 25 nearby allied units when possible.
- Units return to assembly, perimeter, or reserve roles after the attack is defeated.
- Cash trucks can move money toward poorer allied teammates.

## Special Operations

The Tactical AI enables more active use of special Red Alert units in skirmish:

- Engineers capture visible suitable buildings.
- Tanya/commando units demolish eligible targets and guard engineer teams.
- Spies/thieves infiltrate suitable buildings.
- A dedicated three-Chinook Special Missions cycle inserts Tanya, engineer, and
  rocket teams when satellite radar finds a safer rear/flank route.
- Legacy air/naval/APC transports can still insert smaller special teams when
  routes are safer.
- Air insertion rejects known anti-air exposure.
- Naval insertion rejects known naval threat exposure.
- Teams prefer rear/flank insertion cells rather than direct base-front approaches.

## Fairness And Replay Safety

Default behavior uses fair fog-of-war information:

- Visible contacts have high confidence.
- Radar and inferred contacts are weaker.
- Last-seen contacts decay over time.
- Hidden enemy information is not used unless an explicit debug/training flag enables it.

Replay and deterministic safety rules:

- No live external LLM calls control units.
- No wall-clock time drives tactical decisions.
- No direct world mutation is used.
- Orders are ordinary OpenRA orders through the bot queue.
- Candidate tie-breakers are sorted deterministically where decisions matter.

## Logging And After-Action Review

The Tactical AI logs decision-making so behavior can be audited:

- match/player identity
- unit role counts
- enemy contacts and intel confidence
- mission proposals and rejections
- mission phase transitions
- unit assignments
- orders issued
- retreat triggers
- support-power decisions
- losses and outcomes

Python tools under `tools/tactical-ai/` can summarize logs, export JSONL/SQLite-style data, compare matches, and generate after-action prompts. These tools are for offline analysis and tuning, not live unit control.

## How To Use

In Red Alert skirmish, select the `Tactical AI` bot profile. In this fork it is configured as the first/default Red Alert bot profile for new skirmish setup.

YAML bot type:

```yaml
Type: tactical
```

Configuration lives under:

```text
mods/ra/rules/ai.yaml
```

Primary C# implementation lives under:

```text
OpenRA.Mods.Common/Traits/BotModules/TacticalAI/
```

Detailed documentation is published in the repository wiki:

```text
https://github.com/Pummelchen/OpenRA/wiki
```

## Practical Benefits

The main benefit is that skirmish games feel less mechanical and more dynamic:

- fewer blind blob attacks
- faster map discovery
- stronger base defense response
- more active air and naval patrol behavior
- better protection of engineers and special units
- more vehicle-heavy tactical production
- stronger allied-team coordination
- clearer attack thresholds and staging
- artillery uses better target discipline
- post-game logs explain what the AI was trying to do

This makes the fork better suited for large Red Alert skirmish demonstrations, AI behavior experiments, and university-style RTS tactical demos while remaining inside OpenRA's normal deterministic game rules.
