# Air And Support Powers

Air behavior:

- `AirOperationsManager` owns attack-capable aircraft when
  `EnableDedicatedAirOperations` is enabled. This prevents base-wide alerts,
  ordinary mission-board air strikes, and generic posture refreshes from
  stealing aircraft while a patrol, strike, return, repair, or reload cycle is
  active.
- Direct air strikes require at least `MinimumAirStrikeAircraftPerType` ready
  attack aircraft of the same actor type; the Red Alert profile sets this to
  10 and assigns at most 10 aircraft to the package.
- Production intent keeps pushing `need_air_strike_package` while the largest
  ready same-type aircraft group is below the strike threshold plus interceptor
  reserve. Satellite radar opportunities with low anti-air or valuable static
  targets add priority through `RadarAnalyzerAirProductionPriorityBonus`.
- Aircraft waiting for the ten-plane threshold fly aggressive `AttackMove`
  figure-eight scans over all live allied base zones. Patrol targets are spaced
  by aircraft index and recalculated from current team buildings, so active
  aircraft cover more base territory instead of clumping on one waypoint.
- After satellite-grade radar coverage is available, a same-type 10-aircraft
  package asks the radar report for the least protected enemy base opportunity.
  The dedicated controller scores known enemy bases by static objective value,
  local defense, anti-air density, radar opportunity score, and route exposure.
- Approved strike packages switch to hold-fire during ingress, fly multi-point
  flank/rear/edge routes that avoid known anti-air contacts by
  `AirStrikeAntiAirSecurityMargin`, and only attack after reaching the selected
  enemy base objective.
- During ingress, attack, and egress, strike packages request live radar
  guidance every `LiveRadarGuidanceUpdateInterval` ticks while danger is active.
  Fresh anti-air or fighter contacts inside `LiveRadarGuidanceAirScanRadius` or
  the live route corridor can replace the next order with a short avoidance
  waypoint.
- Surviving aircraft leave over the previous route in reverse, return home for
  repair/reload with `Enter`, `Repair`, `RepairNear`, `ReturnToBase`, or a
  fallback move order, then rejoin patrol once recovered to
  `AirOperationsRepairReturnHealthPercent`.
- Transport aircraft are excluded from this waiting patrol. The dedicated
  Special Missions controller owns the three Chinook-style insertion aircraft,
  keeps them landed for boarding, and uses radar-scored rear/flank routes before
  unloading. Those transports also request live radar guidance while ingressing
  or returning so new anti-air contacts can force a detour.
- The attack phase tries to keep hitting static/economy/defense targets near
  the selected base objective. If no such presence remains after
  `AirStrikeCommitTicks`, or the maximum commit window expires, survivors return
  instead of loitering over the enemy base.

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
