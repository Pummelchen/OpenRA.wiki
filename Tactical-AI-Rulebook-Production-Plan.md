# Tactical Rulebook Production Plan

This page converts the gameplay review into a concrete implementation plan for
the Red Alert Tactical AI fork. It is scoped to game behavior only:
deterministic OpenRA orders, fair information by default, and no live external
model control.

## Plan Draft

1. Normalize attack-team doctrine around three dedicated 50-unit attack groups.
2. Put base survival, repairs, power, and key-building protection above optional
   actions.
3. Keep a team defense reserve that protects all allied bases and adds weight to
   the weakest base.
4. Treat economy as a team system: safe harvesters, oil capture/repair, cash
   truck sharing, and power reserve.
5. Make main attacks deliberate: full force gate, staging, weakest-base target,
   separate lanes, no group retreat.
6. Let damaged vehicles and aircraft leave for repair without cancelling the
   attack, then reinforce with stronger combat power.
7. Make special operations a full cycle: load, route, insert, capture/demolish,
   extract or abandon, reload.
8. Keep no-stupid-behavior watchdogs for idle combat units, empty transports,
   aircraft clumping, harvesters in combat, artillery target discipline, and
   support-unit misuse.
9. Keep air and naval behavior capacity-aware so lakes, open seas, patrols, and
   strike packages behave differently.
10. Log commander intent and rule wins so AAR output explains why a rule took
    priority.

## Revision 1

The draft mixed features and priorities. The first revision separates the rules
into command layers so code can apply the highest winning layer first:

1. Base survival layer.
2. Team defense layer.
3. Team economy layer.
4. Main attack layer: dedicated assembly points, 50-unit launch threshold,
   attack lanes, supply streams, and no group retreat.
5. Special operations layer.
6. No-stupid-behavior layer.
7. Air/naval layer: dedicated attack-aircraft controller, aggressive
   figure-eight base patrols, 10-aircraft same-type strike packages,
   radar-selected low-AA routes, live radar detours for dangerous active air
   phases, nuclear-truck interceptors, naval water-budget caps, and transport
   safety.
8. Explainability layer.

## Revision 2

The second revision resolves the main contradiction: attack groups do not
retreat as groups, but damaged vehicles and aircraft may individually leave
below the configured repair threshold. The group keeps attacking, and
replacements move to the combat zone immediately. The replacement target is
200 percent of the departing unit combat power when enough eligible units exist.

The revision also fixes stale wording: dedicated attack groups are 50 units, not
25. Engineer support teams remain separate from the 50-unit attack group.

## Final 10-Phase Implementation Plan

1. **Rulebook Command Layers**: log the commander-intent hierarchy for every bot.
2. **Attack Team Standardization**: keep the Red Alert tactical launch threshold
   at 50 team ground units and align documentation.
3. **Individual Repair With Group Commitment**: let damaged vehicles and
   aircraft leave active attacks without causing a group retreat.
4. **Double-Firepower Replacement**: send eligible replacements toward a
   200 percent replacement-power target.
5. **Attack Group Repair Replacement**: apply repair-return and supply-stream
   rules to launched dedicated attack groups.
6. **Base Survival And Team Defense Documentation**: make survival, repairs,
   power, emergency response, and weakest-base protection explicit.
7. **Economy And Special Operations Documentation**: make safe ore spreading,
   oil capture/repair, cash sharing, and insertion cycles explicit.
8. **No-Stupid-Behavior Documentation**: document watchdog behavior for empty,
   idle, clustered, wrong-target, and support-misused units.
9. **Air/Naval Capacity Documentation**: document strike packages, patrol
   spacing, interceptors, ship caps, and transport safety.
10. **Review, Validation, And Publication**: validate, update the wiki, commit,
    and push only after clean checks.

## Execution Status

All ten phases are now worked down against the fork implementation.

| Phase | Status | Evidence |
| --- | --- | --- |
| 1. Rulebook Command Layers | Done | `TacticalRulebook.SummaryFields()` emits eight `intent_layer_*` fields for every Tactical AI player. |
| 2. Attack Team Standardization | Done | Red Alert uses `TeamAssemblyUnitThreshold: 50`, and `AttackGroupsManager` owns up to three persistent 50-unit groups per Tactical AI player with permanent reservations, radar-selected weakest-base targets, mechanic caps, repair-return handling, and supply streams. |
| 3. Individual Repair With Group Commitment | Done | `MissionBoard` no longer skips damaged-unit repair handling for committed attacks, so the group keeps attacking while damaged vehicles or aircraft leave individually. |
| 4. Double-Firepower Replacement | Done | `DamagedUnitReplacementPowerPercent` defaults to 200 and `MissionBoard` selects replacements toward that target power. |
| 5. Team Assembly Repair Replacement | Done | `AttackGroupsManager` lets individually damaged launched vehicles or aircraft repair while the group keeps attacking, returns recovered members to the frozen target, and sends same-lane supply batches under the existing refill cap. |
| 6. Base Survival And Team Defense Documentation | Done | The rulebook defines base survival and team defense intent layers before the priority table. |
| 7. Economy And Special Operations Documentation | Done | The rulebook defines team economy and special operations intent layers, including oil/cash/transport cycles. |
| 8. No-Stupid-Behavior Documentation | Done | The rulebook defines the no-stupid-behavior layer for idle, clustered, empty, wrong-target, support-misuse, and harvester-combat corrections. |
| 9. Air/Naval Capacity Documentation | Done | The rulebook defines the air/naval capacity layer for aircraft packages, interceptors, patrol spacing, ship caps, and transport safety. |
| 10. Review, Validation, And Publication | Done | The implementation was reviewed for stale rules, mutation hazards, order legality, YAML loading, compile errors, and test regressions before commit and push. |

## Validation Run

- `git diff --check`: passed.
- Stale rule search for obsolete 25-unit/all-in wording: passed; remaining
  matches are removal notes or this execution table.
- `PATH=/usr/local/share/dotnet:$PATH dotnet build OpenRA.Mods.Common/OpenRA.Mods.Common.csproj -c Debug --no-restore`:
  passed with zero build warnings and zero build errors.
- `PATH=/usr/local/share/dotnet:$PATH make check`:
  passed with zero build warnings and zero build errors.
- `PATH=/usr/local/share/dotnet:$PATH ./utility.sh ra --check-yaml`: passed.
- `PATH=/usr/local/share/dotnet:$PATH make tests`: passed, 490 tests passed
  and 2 skipped.
