# Playbooks

`TacticalPlaybookCatalog` provides deterministic default playbooks:

- `ReconBeforeCommitment`
- `EconomyRaid`
- `CombinedArmsBreakthrough`
- `AirGroundStrike`
- `NavalControl`
- `DefenseInDepth`
- `ChokepointAmbush`

`TacticalCommanderBotModule` may optionally replace those defaults with a
validated MiniYaml `Playbooks` block:

```yaml
Playbooks:
    Playbook@EconomyRaid:
        DoctrineTags: raids, mobility
        RequiredMapFeatures: naval_relevant
        MissionType: HarvesterRaid
        RequiredRoles: Raider, Combat
        OptionalRoles: Scout
        ForbiddenRoles: Harvester
        IntelRequirements: enemy_base_confidence_medium
        TriggerConditions: exposed_economy
        UtilityWeights: enemy_economy=80, route_risk=60
        Phases: Recon, Strike, Withdraw
        AbortConditions: force_too_damaged
        SuccessConditions: target_destroyed
        LoggingLabels: raid, economy
        UtilityBias: 70
        FallbackMission: RetreatRefit
```

Supported fields are `Name`, `DoctrineTags`, `MissionType`, `RequiredRoles`,
`OptionalRoles`, `ForbiddenRoles`, `RequiredMapFeatures`,
`ProhibitedMapFeatures`, `IntelRequirements`, `TriggerConditions`,
`UtilityWeights`, `Phases`, `AbortConditions`, `SuccessConditions`,
`LoggingLabels`, `UtilityBias`, and `FallbackMission`.

Mission selection now evaluates required/prohibited map features, required
roles, supported intel requirements, supported trigger conditions, and integer
utility weights. Phase, abort, success, and logging labels are parsed and
preserved for explainability and future executors.

Invalid mission names, role names, negative utility bias, unknown fields,
duplicate playbook names, required/forbidden role conflicts, and empty catalogs
fail YAML validation instead of silently changing behavior.
