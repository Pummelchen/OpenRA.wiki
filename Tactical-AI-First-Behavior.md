# First Behavior

Milestone 1 behavior is active for the Red Alert `tactical` bot profile:

- scouts likely enemy starts when base intel is stale
- defends when a known threat is near own base
- keeps a reserve based on doctrine profile
- raids exposed economy or production targets
- stages before combined-arms assault
- compares candidate missions with utility scoring before committing
- applies bounded LSTM/attention network guidance to mission utility and unit
  selection
- selects assault groups with anti-air, screen, and artillery ordering instead
  of raw first-available blobs
- keeps artillery on fire-discipline: it force-fires static objectives,
  currently stationary visible units, or stable combat areas, but holds/moves
  instead of wasting shots on moving economy targets such as harvesters
- holds attack-capable aircraft in dedicated aggressive figure-eight scans over
  all allied bases until a same-type 10-aircraft strike package is ready, and
  holds unassigned naval combat units in recurring mixed-type shore/sea patrol
  groups instead of leaving them idle
- keeps idle naval transports away from shore until a transport mission needs
  them
- approves deliberate air strikes only when at least 10 ready attack aircraft
  of the same type can fly together after satellite radar is active, then uses
  hold-fire flank/rear/edge routes around known anti-air before the final target
  order, live radar avoidance against new air-defense contacts, and
  reverse-route repair/reload return
- requests live radar guidance for active Chinook insertions, special-mission
  ground teams, air-strike packages, and launched attack groups so aircraft can
  detour and ground teams can spread into better setups against incoming mobile
  defenders
- posts unassigned ground combat units into a base perimeter: most units face
  the highest known enemy danger axis and the rest guard critical buildings
- asks base construction for local key-building anti-air/land defenses and
  outer-perimeter defenses, with obsolete inner defenses sold after expansion
- raises a base-wide perimeter alert when the base is attacked so in-base
  mobile tactical forces stop idling and push toward the threat with normal
  stance/movement orders
- sends cheap scout soldiers in deterministic radial sweeps toward map edges
  to uncover terrain faster
- withholds offensive enemy-base operations until at least 50 available ground
  combat units are ready, including 20 tank-role units and 30 supporting units
- retreats/refits ordinary tactical groups when group damage crosses the
  configured threshold; committed major assaults only withdraw when visible
  enemy defensive strength is stronger than the configured assault threshold
- forms dedicated Chinook Special Mission teams with Tanya/commando, engineer,
  and rocket-soldier roles, while legacy special-operations teams can still use
  spies/thieves, landing craft, or APCs for smaller capture/infiltration plans
- reserves three Chinook-style transports per AI, loads each one to the
  configured team mix, and launches the air insertion only after
  satellite-grade radar can score the route
- chooses rear or flank insertion cells away from the direct own-base-to-target
  axis, rejects air routes with known anti-air exposure, rejects naval routes
  with known naval threat exposure, and aborts when the objective becomes too
  heavily guarded
- issues normal game orders for specialist duties: Tanya uses `C4`, engineers
  use `CaptureActor`, and spies/thieves use `Infiltrate`
- keeps engineers out of 50-unit dedicated attack groups; separate protected engineer
  support teams with rifle, rocket, and Tanya/commando guards trail launched
  attacks at a safe distance before attempting capture or demolition
- accumulates a side surprise force of configured tank-role units and rocket
  soldiers, parks it away from the main axis, and launches a direct
  `SurpriseAssault` when the reserve is complete

The module issues only normal orders: `Move`, `AttackMove`, `Attack`,
`EnterTransport`, `Unload`, `C4`, `CaptureActor`, `Infiltrate`,
`SetUnitStance`, `ForceAttack`, `ReturnToBase`, and support-power orders.
