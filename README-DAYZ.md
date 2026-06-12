# FCNPC — DayZ fork

Fork of [ZiGGi/FCNPC](https://github.com/ZiGGi/FCNPC) v2.0.11 (SA-MP 0.3.7 R2) with fixes
made for a DayZ-style gamemode with 150+ FCNPC bots driven by a Detour navmesh
(see the companion `dayz-navmesh` plugin).

## Changes vs upstream

- **`CPlayerData::UpdateHeightPos` (MOVE_MODE_COLANDREAS) ground-snap rewrite** —
  the stock code raycast the ground from `m_vecDestination.fZ` downward and, on a miss,
  from `destZ + 1000` downward. Any transient clip below the road made that fallback
  grab the surface of a canopy / roof / fence-top **above** the NPC and teleport it on
  top ("roof-TP wars"). The ground is now searched in a tight window around the NPC's
  **current** z (`+0.6 / -3.0`, one recovery pass `+3.5 / -50`). Roofs, drive-under
  canopies and fence tops can no longer be picked. *(2026-06-13)*
- Anti-phase shield: chest-height (0.6m) pre-check before the full ColAndreas
  raycast pass — ~5x fewer CA raycasts in open movement. *(2026-05-27)*
- Misc. hot-path tuning for large bot counts.

## Build (Windows)

Visual Studio 2022, CMake-generated solution:

```
cmake -B build_v143 -A Win32
msbuild build_v143\FCNPC.sln /p:Configuration=Release /p:Platform=Win32
```

Dependency: [bullet3](https://github.com/bulletphysics/bullet3) is expected in
`lib/bullet3` (git submodule in upstream; clone it there before configuring).

## License

Apache License 2.0 — same as upstream, see `LICENSE`. Original authors:
OrMisicL (2013–2015), ziggi (2016+). This fork only adds the changes listed above.
