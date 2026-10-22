# Current Design

Status: P2-89, 2026-10-22.

The robot is a 4WD skid-steer platform with a modular PETG v3 chassis and one
shared, tilting pair of flywheels for both ball collection and launch.

## Shared flywheel

- Two counter-rotating pneumatic wheels form the ball nip.
- One D5065-270KV directly drives each wheel.
- The complete module tilts as one assembly: −3° collection, 0° transport and
  +15…+20° stationary launch.
- P2-40 geometry is frozen. Physical traction, launch performance and rotating
  hardware are not yet certified.

Two nominal 200×50 pneumatic wheels were ordered as measurement samples. The
seller reports 192 mm outer diameter, 48 mm tread width and 760 g mass; these
are not physical measurements. The D5065 axis spacing will be adjustable, but
the final range remains open until both wheels are received and measured.

## Ball path and basket

- R75/75° passive ski with P2-85 brackets and wall forks.
- Selector rails at Y±55 mm.
- Tilted sensor arch and deflector.
- Upright front wall, top Z235, with a fail-closed 80×80 mm feed door.
- Basket designed for 45 balls; physical acceptance is 40 mandatory and
  balls 41–45 best-effort until the cardboard mockup/pile-retention test.

## Chassis and drive

The complete modular v3/P2-78 PETG chassis is printed, including sockets,
terminal sleeves, side braces, corners and crossbars. Drive is 4WD skid steer
with four FIT0403 motors. One pair/two HPI Baja 170×80 wheels is confirmed;
the identity of the other two drive wheels requires user confirmation.

No new holes may be added to the printed chassis. Active interfaces must pass
hole-axis alignment, STL connected-component and full hardware/tool-access
checks.

## Rear pod and electronics

Rear pod v2 carries the Mega 2560, keyed perfboard, Pi 5, UGREEN power bank,
MPU6050 and four external BTS7960 drivers. The verified Rev-C wiring/firmware
mapping is drive-left, drive-right, intake-left and intake-right. The two intake
channels each drive one FIT0186. Flywheel/D5065 controllers are separate and
have not been selected.

Safety signals include E-stop D33, START D32, ARMED LED D34, break beams
D36/D37 and PCA9685 support. Parkside X20V batteries/docks remain provisional
and have not been purchased.

M3 Ruthex heat-set inserts are allowed for moderate-load covers, holders and
docks. Main load-bearing M4 joints remain through-bolted with washers and nyloc
nuts.

## Body, runtime and open gates

Concept F is selected. Rear panels are designed but remain on print hold;
side/front panels wait for the basket mockup.

Canonical runtime is native Ubuntu 24.04 + ROS 2 Jazzy + Gazebo Harmonic. The
Ubuntu 26.04 development PC runs the same 24.04/Jazzy environment through
`docker/jazzy/run.sh`. Humble Docker and Webots are historical only.

Open physical gates are the PSU drive test, TPU-to-ball friction measurement,
basket mockup/pile retention, ski hand test, control-panel proof load and the
received wheel/Parkside measurements. Major purchases remain frozen until
physical drive motion is confirmed, except inexpensive measurement samples.
