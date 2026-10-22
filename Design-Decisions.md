# Design Decisions

This page summarizes the current decision chain. Detailed calculations and
experimental evidence remain in the repository documentation.

## Platform and runtime

- **2026-06-07 — Webots to Gazebo/ROS 2.** Webots was removed as the active
  runtime. The comparative rationale was not preserved.
- **2026-07-23 — Humble to Jazzy.** Ubuntu 24.04/Jazzy became canonical after
  Humble failed with the Jazzy Nav2 plugin configuration while native Jazzy
  completed the route.

## Ball handling

- **2026-07-10 — single top roller to dual-wheel intake.** The single roller
  had a narrow operating window and unstable release behavior.
- **2026-08-26 — standalone flywheel study.** A separate direct-drive launcher
  was frozen for capability studies, but not manufacturing.
- **2026-10-11 — shared rotating flywheel.** One wheel pair serves intake and
  launch to reduce packaging and duplicated motors/controllers. A complete
  cost comparison was not preserved.
- **2026-10-11 — 200 mm class over 160 mm.** The larger wheel can reach the
  30 m/s reference below D5065 theoretical no-load speed.
- **2026-10-12 — P2-40 geometry.** −3° collection, 0° transport and
  +15…+20° launch passed the selected static gates.
- **2026-10-13 — basket capacity.** Design for 45, but require 40 in the
  physical test; 41–45 are best-effort.
- **2026-10-17 — R75/75 and closed front basket.** Tilted arch, deflector,
  upright wall and fail-closed feed door replaced the older arrangement.

## Physical-build discipline

- **2026-10-17 — performance/purchase freeze.** No major purchase before the
  physical drive test, except inexpensive measurement samples.
- **2026-10-19 — modular v3/P2-78.** Sockets, terminal sleeves and side braces
  replaced fragile T-clamps and the P2-77 centre node.
- **2026-10-19 — rear pod v2.** An upright electronics plate replaced the v1
  stack of printed shelves.
- **2026-10-19 to 2026-10-22 — no new chassis holes.** Real failures in ski
  bosses, corner ties/stays and side-frame access led to permanent alignment,
  connected-component and assemblability checks.
- **2026-10-20 — body concept F.** A–E and v3 were archived; rear F panels
  remain on print hold.
- **2026-10-22 — M3 heat-set inserts.** Allowed for moderate-load holders and
  docks, never as a substitute for main through-bolted M4 joints.
- **2026-10-22 — pneumatic flywheel samples.** Seller-reported 192 mm diameter
  implies adjustable D5065 axis spacing; final range is open pending measurement.
