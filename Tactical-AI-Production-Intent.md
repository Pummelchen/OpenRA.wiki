# Production Intent

`ProductionIntent` logs tactical demand signals:

- `need_scouts`
- `need_anti_air`
- `need_artillery`
- `need_naval_units`
- `need_transports`
- `need_aircraft`
- `need_air_strike_package`
- `need_engineers`
- `need_engineer_soldier_guards`
- `need_engineer_rocket_guards`
- `need_engineer_support_engineers`
- `need_engineer_support_rifle_guards`
- `need_engineer_support_rocket_guards`
- `need_engineer_support_commandos`
- `need_attack_team_commandos`
- `need_repair_refit`
- `need_mobile_reserve`
- `need_heavy_vehicles`
- `need_vehicle_support`
- `need_core_combat_units`
- `need_base_defense`
- `need_power_recovery`
- `need_power_reserve`
- `need_radar_recovery`
- `need_naval_production`
- `need_air_production`
- `need_tech_recovery`
- `need_economy_expansion`
- `need_redundant_radar`
- `need_redundant_weapon_factory`
- `need_redundant_soldier_factory`
- `need_redundant_construction_yard`
- `need_redundant_airfield`
- `need_redundant_helipad`
- `need_redundant_naval_production`
- `need_paratrooper_bunkers`
- `need_special_operations_team`
- `need_infiltration_transport`
- `need_key_air_defense`
- `need_key_land_defense`
- `need_key_wall_defense`
- `need_perimeter_defense`
- `need_mine_layers`
- `need_special_utility_units`
- `need_surprise_force_tanks`
- `need_surprise_force_rocket_soldiers`

The Tactical AI sends bounded requests through existing
`IBotRequestUnitProduction` implementations and through the new
`IBotRequestBuildingProduction` interface implemented by `BaseBuilderBotModule`.
It can request several distinct tactical needs in one intent cycle, capped by
`MaximumProductionIntentRequestsPerCycle`.

It does not mutate production queues directly. `ProductionIntent` first filters
candidate actors against currently buildable queue items, then submits bounded
requests. `UnitBuilderBotModule` and `BaseBuilderBotModule` remain responsible
for queue choice, cash checks, build limits, delays, placement, and normal
`StartProduction` / `PlaceBuilding` orders. External requests now respect the
same configured unit/building limits and delays as ordinary bot production.

Neural and adaptive role priorities can boost demand scores, but they do not
override build legality, fog-of-war rules, prerequisites, or queue ownership.

The Red Alert Tactical AI profile has a separate tactical unit-builder budget.
It lowers ordinary infantry weights while keeping scouts, rocket soldiers,
engineers, spies/thieves, and commandos in the mix, then raises the vehicle
budget for heavy tanks, mammoth-class tanks where legal, artillery, V2
launchers, and other configured high-value vehicles. Production intent now
raises an early `need_heavy_vehicles` signal when tank or artillery floors are
not met, and maps reserve/support/core-combat needs to vehicle-first candidate
lists before falling back to ordinary buildable combat actors.

Dedicated attack-group demand uses `need_core_combat_units` until
`AttackGroupsManager` has reserved enough eligible ground combat units for the
configured group count. With the Red Alert defaults this means three 50-unit
groups first, then continued pressure toward one 50-unit supply stream behind
each launched group.

Dedicated Air Operations demand uses `need_air_strike_package` until the
largest same-type attack-aircraft group reaches the ten-aircraft strike
threshold plus the configured nuclear/demolition-truck interceptor reserve.
Aircraft already reserved by `AirOperationsManager` still count toward package
readiness, because they are patrolling or cycling through repair/reload rather
than being unavailable to the dedicated air controller.

Special Mission demand maintains the full Chinook package before launch:
`need_special_mission_air_transports`, `need_special_mission_tanyas`,
`need_special_mission_engineers`, and
`need_special_mission_rocket_soldiers`. The default Red Alert profile aims for
three Chinooks, each loaded with two Tanya/commando units, two engineers, and
four rocket soldiers. Legacy special-operations demand still asks for configured
Tanya/engineer/spy/thief actor types and insertion transports when fair intel
has identified a valuable enemy building that is suitable for a smaller capture,
infiltration, or demolition attempt. The normal builders still decide whether
the requested unit is legal for the current faction, prerequisites, queue, and
map.

Engineer close-guard demand is active whenever live engineers are walking or
standing on the map without enough unassigned configured escorts. The Red Alert
profile requests one rifle soldier and one rocket soldier per live engineer,
then the posture manager keeps those guards near the engineer with normal
orders. Assigned mission units are not counted as available guards, so capture
and special-operations activity creates replacement production pressure instead
of stripping other missions.

Engineer support-team demand builds the protected capture groups used by
dedicated attack-group pushes. The Red Alert profile targets up to six teams,
each with one engineer, one rifle guard, one rocket guard, and two to three
Tanya/commando guards before the team may trail a launched attack. These
requests are production hints only; the normal builders still enforce faction
legality, prerequisites, costs, queues, and unit limits.

Attack-team commando demand keeps a separate pool of Tanya-style commandos
available for deliberate ground assaults and dedicated attack groups. The Red
Alert skirmish rules allow enough Tanya units for these escort duties, while
normal production queues still enforce faction legality, tech, cash,
prerequisites, costs, queues, and unit limits.

Base-defense demand is split into two budgets. Key buildings request their own
nearby anti-air and land-defense structures plus sparse wall/fence segments
where those segments will not block factories, refineries, or naval production.
Outer-perimeter demand counts only static defenses that are not already serving
as key-building guards, so production intent does not satisfy the perimeter by
overbuilding around the construction yard alone. The three deterministic
tactical advisors and adaptive learner feed their base-defense mission bias into
these priorities, making base hardening advice part of the same tactical signal
path as mission selection.

Special utility demand covers practical Red Alert skirmish units such as
minelayers, medics, mechanics, mobile gap generators, radar jammers, demo
trucks, chrono tanks, and MAD tanks when the current faction and prerequisites
permit them. Surprise-force demand keeps requesting configured tank and rocket
soldier actors until the dedicated side reserve can launch.

Base resilience demand now keeps a 25 percent generated-power reserve above
current base drain for the Tactical AI profile. After the configured
`RedundancyBuildLeadTicks`, production intent starts working toward the
`LateGameRedundancyTick` target (15 minutes in Red Alert at the default tick
rate): three radars, three weapon factories, three infantry-production
buildings, three construction yards via MCV requests, and up to five
faction-legal airfields, helipads, and naval yards on suitable maps. These are
normal production requests; the existing builders still reject illegal faction,
tech-level, cash, map-water, queue, limit, or placement cases.

Anti-paratrooper hardening is modeled as scattered bunker demand. The Red Alert
profile requests configured bunker actors once the base is developed enough,
scaling from a minimum target and then by total building count. Placement remains
under `BaseBuilderBotModule`, so bunkers use the same key-building, perimeter,
and remote-cluster placement rules as other tactical defenses.
