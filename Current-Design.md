# Current Design

Status: P2-89c, 2026-10-22.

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
P2-53 used frozen Ø200×60 mm wheel solids, so the ordered tread is 12 mm
narrower than that surrogate; lateral hub/cheek and clearance checks must be
repeated after measurement.

## Tilt mechanism

The decided baseline is one existing FIT0186 driving a single-start Tr8×2
screw through an offset 1:1 toothed belt. The older P16-50-256-12-S remains a
compact fallback, not the current actuator. Calculated −3° to +20° travel is
4.20 s ideal/no-load; use 4.5–6 s as the design range until torque, thermal,
belt-efficiency, backdrive and backlash tests are complete.

At +20° the actuator preloads mandatory symmetric seating stops. Launch load
flows yoke → stops → arch, not through the screw. External endpoint switches
at −3°/+20° provide homing and position confirmation; independent mechanical
emergency stops are at −12°/+22°. A spring-retained manual transport pin is
allowed only while stationary and unpowered.

Primary position feedback is an AS5600 (`0x36`) on the hinge for absolute
angle. The endpoint switches provide independent homing/reference and
confirmation. The FIT0186 encoder is optional diagnostic feedback only.
Tr8/nut, belt hardware, AS5600/magnet, endpoint switches and the regulated
12 V stage have not been purchased; they are planned after the drive test.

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
MPU6050 and four external BTS7960 drivers. Rev-C and the current firmware still
implement drive-left, drive-right, intake-left and intake-right. The decided
target allocation, not yet implemented, is:

1. BTS #1: left drive pair, D5/D6, EN D30;
2. BTS #2: right drive pair, D9/D10, EN D31;
3. BTS #3: tilt FIT0186+Tr8×2, D44/D45, EN D40;
4. BTS #4: spare, currently D46/D11, EN D42.

Implementation uses AS5600 absolute angle on shared I²C D20/D21 and −3°/+20°
endpoint switches, direction-specific hardware interruption of R_EN/L_EN and
stall detection from R_IS/L_IS. Only if the optional motor encoder is fitted
does it need Mega pin-change inputs; A10/A11 is the least disruptive routed
candidate. IS needs bench calibration and complements fuse/timeout; it is not
a validated precision current loop. Rev-C currently bridges R_EN/L_EN and
routes neither IS nor endpoint signals, so a reviewed netlist/harness and
firmware change are required.

BTS #3/FIT0186 uses a separate fused regulated 12 V rail from the Parkside
power tree. Rev-C carries no motor power. Raw Parkside voltage with a duty cap
is only a temporary contingency, not the baseline. The suitable DC-DC stage
has not been selected or purchased. No implementation change is authorized
before the physical drive test.

Flywheel/D5065 controllers are separate and have not been selected.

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
received wheel/Parkside measurements. Tilt implementation additionally needs
the revised netlist/harness, firmware, endpoint/homing logic, directional
hardware limits, AS5600 calibration, regulated 12 V stage, IS thresholds and
FIT0186/Tr8 current/thermal/backdrive tests.
Major purchases remain frozen until physical drive motion is confirmed, except
inexpensive measurement samples.
