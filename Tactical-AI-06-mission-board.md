# Mission Board

Implemented classes:

- `MissionBoard`
- `TacticalMission`
- `TacticalMissionProposal`
- `TargetPriorityModel`

Supported active mission types:

- `Recon`
- `BaseDefense`
- `HarvesterRaid`
- `PowerPlantRaid`
- `AntiAirSuppression`
- `CombinedArmsAssault`
- `RetreatRefit`
- `AirStrike`
- `NavalControl`
- `AmphibiousLanding`
- `Ambush`
- `Counterattack`

The mission board now generates deterministic mission proposals and scores them
before approval. Utility combines objective value, intel confidence, force
readiness, timing opportunity, doctrine bias, difficulty modifiers, playbook
bias, neural-network bias, optional adaptive-training bias, path/AA/naval risk,
base exposure, opportunity cost, overextension, and stale-intel penalties.

Strategic missions respect the difficulty profile's simultaneous-mission
budget. Defensive and retreat/refit missions can still preempt when needed.
Actor reservations are rebuilt from active missions after pruning so retreat
missions keep their assigned survivors. Mission and proposal actor assignments
are sorted and de-duplicated before orders are issued, avoiding duplicate
orders when one actor has multiple tactical roles.
