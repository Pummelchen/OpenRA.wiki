# Air And Support Powers

Air behavior:

- `AirStrike` targets the weakest defended known enemy base when anti-air
  threat and ingress-route exposure are acceptable.
- Direct air strikes require at least `MinimumAirStrikeAircraftPerType` ready
  attack aircraft of the same actor type; the Red Alert profile sets this to
  10 and assigns at most 10 aircraft to the package.
- Production intent keeps pushing `need_air_strike_package` while the largest
  ready same-type aircraft group is below the strike threshold plus interceptor
  reserve. Satellite radar opportunities with low anti-air or valuable static
  targets add priority through `RadarAnalyzerAirProductionPriorityBonus`.
- Unassigned attack-capable aircraft do not join single-aircraft strike runs.
  They are grouped by actor type and patrol allied base outer perimeters using
  refreshed loop waypoints every `AirPatrolOrderInterval` ticks. The patrol
  zone is recalculated from current team buildings, so aircraft follow the base
  footprint as it expands, shrinks, or loses structures. Patrol aircraft use an
  aggressive stance while guarding the base loop.
- Once a 10-aircraft same-type attack package is approved, the wing switches to
  hold-fire discipline during ingress, flies two deterministic flanking/rear
  waypoints around known anti-air contacts using `AirStrikeAntiAirSecurityMargin`,
  and only then receives its final target order. This avoids the direct
  own-base-to-enemy-base line and reduces distraction by unrelated targets.
- Transport aircraft are excluded from this waiting patrol. The dedicated
  Special Missions controller owns the three Chinook-style insertion aircraft,
  keeps them landed for boarding, and uses radar-scored rear/flank routes before
  unloading.
- Aircraft are recalled after `AirStrikeCommitTicks`.

Support powers:

- `TacticalSupportPowerCoordinator` scans ready powers at `SupportPowerScanInterval`.
- Targets require `SupportPowerMinimumConfidence` and `SupportPowerMinimumTargetValue`.
- The coordinator scores every ready power against eligible contacts and picks
  the best power/target pair.
- Airstrike-like powers penalize anti-air density; paratrooper/spawn powers
  prefer lower-threat economy or rear-area targets; nuke-like powers prefer
  high-value clusters.
- Target choice is biased toward active pressure missions, so powers can land
  near ongoing assaults, artillery sieges, raids, air strikes, naval control,
  amphibious landings, decoys, or counterattacks.
- Spyplane/recon powers may target the likely enemy start or stale base cell
  even when no eligible enemy contact is currently visible.
- Support-power logs include a mission hint such as `AirStrike`,
  `ParatrooperDrop`, or `Recon`, plus score, confidence, cluster value,
  anti-air penalty, and synchronization state.
- Orders use OpenRA's existing support-power order path.
