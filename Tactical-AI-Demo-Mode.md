# Demo Mode

The `university_demo` difficulty profile is configured for explainability-heavy tactical runs. It enables readable doctrine, difficulty, mission, order, support-power, production-intent, retreat, and outcome logs.
The Red Alert tactical profile also enables `EnableDemoAnnotations`, which
emits `MapAnnotation` events containing active missions, map class,
chokepoints, landing zones, shoreline counts, and contact counts for offline
overlay/report generation.

Reports must separate:

- known facts
- inferred contacts
- decisions
- rejected options
- mission outcomes

Debug omniscience remains disabled unless explicitly enabled by YAML.
