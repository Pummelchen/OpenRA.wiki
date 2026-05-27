# Naval Operations

`TerrainGraph` marks maps as naval or amphibious when cached water and
shoreline analysis, naval contacts, or own naval production make sea lanes
relevant. `NavalControl` assigns naval combat units to contest known enemy
naval units, naval production, shoreline production, or a likely landing/shore
approach when no better contact exists.

Outside explicit naval missions, the posture manager keeps unassigned ships
active. Naval combat units are split into deterministic mixed-type groups, with
up to five ships of each naval actor type per group, and receive recurring
`AttackMove` shore scans, sea-lane scans on large water maps, or support orders
near active base-defense and assault targets. This gives ships regular movement
and target checks without letting them override assigned missions.

Naval transports are treated differently from combat ships. If they are not
assigned to a transport or amphibious mission, they receive only safe-hold
`Move` orders toward water cells that are farther from shore and lower known
threat, keeping them available instead of exposing them to shoreline defenses.

`AmphibiousLanding` now assembles naval transports, escorts, and passenger
combat units, issues normal `EnterTransport`, `AttackMove`, and `Unload`
orders, and chooses a low-threat landing zone from shoreline and water-region
analysis. It requires transports, escorts, combat units, and medium-confidence
enemy target intel before approval so it does not unload unsupported forces into
unscouted defenses.

If the selected landing route has high naval exposure, the mission board can
propose `NavalControl` first as an escort/control mission. Naval proposals log
route risk and naval exposure so sea-lane behavior can be reviewed in AAR
reports.
