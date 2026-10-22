# 4WD Robot Baseline

Status: merged baseline.

The current physical prototype direction is a 4WD skid-steer tennis robot base
with a LiDAR-first court survey, OAK-D camera confirmation, and separate motion
MCU safety control.

## Baseline decisions

| Area | Decision |
|---|---|
| Drive base | 4WD skid-steer, four driven wheels, no caster dependency |
| Motion MCU | Arduino Mega 2560 |
| Motor drivers | Four external BTS7960: drive-left/right + intake-left/right in Rev-C bring-up wiring |
| Compute | Raspberry Pi 5 16GB with NVMe boot storage |
| Primary survey sensor | Low 360-degree RPLIDAR C1 |
| Camera role in survey | OAK-D confirms the net only; it does not define geometry |
| Court geometry | LiDAR occupancy plus standard court dimensions from the net anchor |
| Survey output | Court Knowledge Model v2 / `court_boundary.json` |

The complete modular v3/P2-78 PETG chassis is printed. One pair/two HPI Baja
170×80 drive wheels is confirmed; the other two require user confirmation.
See [Current Design](Current-Design) for the shared flywheel and rear pod.

## Survey baseline

The completed 4WD survey flow:

- starts from the map start pose,
- locks the net,
- covers the court and fence perimeter,
- approaches the far fence closely enough for dense mapping,
- returns toward the start side to avoid net-side gaps,
- saves map artifacts and the Court Knowledge Model,
- exposes survey lifecycle state in the dashboard.

Latest validated run:

| Metric | Result |
|---|---|
| Survey result | OK |
| Completed | true |
| Runtime | 136.8 seconds |
| Map artifacts | saved |
| Static corner fixtures | 4 perimeter fixtures detected |

## Database baseline

Survey storage keeps only the latest survey per court in the active table. Older
surveys move to an audit/archive table with a six-month retention period.

## Source documents

Repository source-of-truth documents:

- `docs/survey/court-survey-v2-spec-el.md`
- `docs/survey/court-knowledge-model-specification.md`
- `docs/hardware/unified-keyed-perfboard-wiring-el.md`
- `docs/hardware/hardware-bom-el.md`
- `docs/process/telemetry-architecture-el.md`
- `arduino/motion/README.md`
