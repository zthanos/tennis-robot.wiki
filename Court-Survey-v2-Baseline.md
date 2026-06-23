# Court Survey v2 Baseline

Status: completed baseline.

Court Survey v2 is the current accepted way to measure a tennis court before
collection. It builds the Court Knowledge Model from LiDAR occupancy and uses
the OAK-D camera only to confirm the net.

## Completed behavior

The baseline survey flow:

- starts from the map start pose,
- confirms and locks the net,
- uses LiDAR to measure fences, net distance, clearance, obstacles, and court
  surroundings,
- derives painted court lines from the locked net anchor plus standard tennis
  dimensions,
- drives the coverage route close enough to the far fence to avoid unmapped
  gaps,
- returns toward the start side to avoid gaps near the net side,
- saves the Court Knowledge Model and map artifacts,
- publishes survey lifecycle state for the dashboard.

## Sensor contract

| Sensor | Survey role |
|---|---|
| 360-degree LiDAR | Primary geometry source for net distance, fences, obstacles, clearances, and occupancy |
| OAK-D camera | Net confirmation only during Phase 1 |
| Odometry / pose | Survey path, map-frame points, and return-to-start behavior |

The OAK-D does not define court geometry in this baseline. Court lines are not
measured visually; they are derived from the net anchor and standard dimensions.

## Validated run

Latest accepted run:

| Metric | Result |
|---|---|
| Result | OK |
| Completed | true |
| Runtime | 136.8 seconds |
| Target budget | under 4 minutes |
| Map artifacts | saved |
| Corner fixtures | 4 `perimeter_fixture` obstacles detected |

## Stored output

The active output is `runtime/court_boundary.json` using the Court Knowledge
Model v2 schema. The database keeps only the latest active survey per court and
moves older surveys to the audit/archive table with six-month retention.

## Dashboard baseline

The dashboard must show the survey lifecycle clearly:

- idle / ready to start,
- running,
- current phase and elapsed time,
- completed / failed result,
- saved map and active court model status.

## Source documents

Repository source-of-truth documents:

- `docs/court-survey-v2-spec-el.md`
- `docs/court-knowledge-model-specification.md`
- `scripts/control_panel.py`
- `scripts/db_store.py`
- `ros2_ws/src/tennis_robot/tennis_robot/court_survey_v2_node.py`
- `ros2_ws/src/tennis_robot/tennis_robot/court_extraction.py`

