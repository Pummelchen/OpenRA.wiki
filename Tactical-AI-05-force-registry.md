# Force Registry

Implemented classes:

- `ForceRegistry`
- `UnitRoleClassifier`
- `TacticalUnitRecord`
- `ForceReadiness`

Roles are inferred from traits first and RA YAML actor-type hints second. Harvesters and engineers are excluded from ordinary combat missions. Tanya/commando, engineer, spy, and thief actors are classified as special forces so the mission board can assign them to capture, demolition, and infiltration missions instead of wasting them in attack blobs. Aircraft and naval combat units are tracked separately from ordinary ground combat readiness, so land missions do not accidentally consume ships or aircraft. Artillery is separated from screen units so grouped attack orders can send screen units first and artillery second.
