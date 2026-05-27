# Terrain And Route Risk

Implemented classes:

- `TerrainGraph`
- `TacticalRouteScore`

The terrain model performs a deterministic cached map scan. It counts land,
water, resource, shoreline, bridge-like, chokepoint, and landing-zone cells,
then builds land/water connected regions and articulation-style chokepoint
markers. It classifies maps as land-dominant, naval-relevant,
island/amphibious, chokepoint-heavy, bridge-critical, or high-expansion.

Route scoring first attempts a bounded deterministic ground-route search through
the cached land graph. If no valid land route exists, it falls back to a
straight-segment estimate. Scores include path length, known and stale threat
exposure, anti-air exposure, naval exposure, chokepoint risk, bridge risk,
friendly fallback coverage, and retreat availability. The graph also selects
staging, fallback, ambush, and landing areas for mission executors.

This is deliberately bounded and deterministic. Route searches are capped,
cached by route/intel checksum, and only run from the Tactical AI tick/proposal
path, not as an unbounded per-unit micro loop.
