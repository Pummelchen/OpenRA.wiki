# World Model And Intel

Implemented classes:

- `WorldModel`
- `IntelMap`
- `EnemyContact`
- `EnemyBaseModel`

The Tactical AI observes own actors, own buildings, visible enemy actors, enemy players, base center, radar status, air production, and naval production. Enemy contacts are stored per bot player and decay over time.

Default behavior is fair fog-of-war. Visible actors use `CanBeViewedByPlayer(player)`. Attack notifications can add an `AttackedUs` contact, but hidden omniscient scanning is not used.
