# Defense, Traps, And Counterattack

Current implementation:

- `BaseDefense` preempts lower-priority strategic mission proposals.
- `BaseDefense` now covers both base-center threats and threats near own
  harvesters/refineries, with nearby mobile defenders selected first.
- Doctrine profiles expose defensive, ambush, and reserve bias.
- Default playbooks include `DefenseInDepth` and `ChokepointAmbush`.
- `Ambush` missions can occupy cached chokepoint cells when doctrine and force
  readiness support defense in depth.
- `ChokepointHold` missions can establish a defensive layer between the enemy
  and the base on chokepoint-heavy maps.
- `Counterattack` missions can trigger after base defense completion against
  nearby overextended contacts.
- `Decoy` missions can assign cheap raiding units to a secondary approach while
  an active pressure mission is underway.
- Default playbooks now include `ChokepointHold`, `CounterattackAfterDefense`,
  and `DecoyPressure` in addition to the earlier defense and ambush playbooks.
- Tactical base construction places anti-air and land defenses around key
  buildings first, then biases perimeter defenses toward the strongest current
  threat sector while keeping weaker sectors covered.
- Expanded bases can prune obsolete static defenses that are neither protecting
  a key building nor serving the outer perimeter, selling one structure per
  interval when no visible enemy is close enough to make pruning risky.
- Sparse wall, fence, and sandbag placement is allowed near suitable key
  buildings, but it avoids blocking vehicle, infantry, harvester, and naval
  production flow around factories and refineries.
- Defense and wall placement adjacency is extended in the Red Alert rules so
  remote tactical defense clusters can be built beyond the normal compact base
  footprint. These clusters are counted as legitimate tactical defenses and are
  not pruned as obsolete inner-base clutter.
- Allied Tactical AI players pool a configured share of eligible ground combat
  units for team defense, distribute those units across allied base perimeters,
  and assign an extra quota weight to the weakest defended allied base.
- Team emergency defense pauses normal assembly/defense pool orders, scans
  outward from the attacked base section until 25 selected allied mobile units
  are found where possible, and releases those responders back to normal pools
  after the threat is cleared.
- Base-wide perimeter alerts pull in-base mobile tactical units toward active
  perimeter attacks, allowing paratrooper or airstrike-style emergency support
  but excluding superweapons.
- Attack notifications from buildings or base/perimeter units update the
  defense-construction focus, so new tactical defenses bias toward the attacked
  sector.
- A `SurpriseAssault` reserve can accumulate away from the main defense line
  and commit to a deep attack after reaching its configured tank and rocket
  soldier thresholds.
