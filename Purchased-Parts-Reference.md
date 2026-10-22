# Purchased Parts Reference

This page records committed or purchased parts as a project reference. It does
not include prices, payment details, order numbers, delivery addresses, or cost
totals. Those details stay in private/order-tracking documents when needed.

## Purchased or committed parts

| Part | Area | Quantity | Role | Reference status |
|---|---:|---:|---|---|
| Waveshare / Slamtec RPLIDAR C1 360-degree LiDAR | Sensors / navigation | 1 | Low 2D LiDAR for court survey, fence mapping, obstacle geometry, shadow zones, and navigation costmaps | Purchased |
| DFRobot DC motor 12V 251rpm (FIT0186) | Collector | 1 | Collector intake or lift-wheel motor for bench validation | Purchased  |
| SparkFun TB6612FNG dual motor driver | Collector | 1 | Collector motor-driver bench validation | Purchased  |
| Arduino Nano V3 compatible board | Collector | 1 | Collector MCU bench tests for motor, encoder, and IR beam experiments | Purchased  |
| MB102 400-point breadboard | Collector / bench | 1 | Temporary bench wiring for collector experiments | Purchased  |
| Male-to-male jumper wires, 0.15 m pack | Collector / bench | 2 packs | Temporary bench wiring | Purchased  |
| 12V 2A bench power supply | Collector / bench | 1 | Low-power bench supply for collector experiments | Purchased  |
| HPI Baja rear wheel 170×80 mm | Drive | 1 pair / 2 wheels | Confirmed drive-wheel pair; remaining two drive wheels require user confirmation | Purchased |
| Ruthex RX-M3x5.7 heat-set inserts | Mechanical service joints | 100 | Moderate-load covers, holders and docks; not main M4 joints | Ordered |
| Pneumatic flywheel wheel, nominal 200×50 | Shared flywheel | 2 | Measurement samples; seller reports Ø192/48/760 g, final axis range pending measurement | Ordered |

## Planned baseline parts

These are part of the current hardware baseline but should remain separate from
the purchased list until confirmed as bought.

| Part | Area | Role |
|---|---|---|
| Arduino Mega 2560 Rev3 | Motion | Motion MCU for 4WD drive, arming, timeout, encoders, and telemetry |
| Dedicated D5065 motor controllers | Shared flywheel | Two controllers with current/speed telemetry and safe braking/disable; not yet selected |
| Four 12V geared DC motors with encoders | Motion | 4WD skid-steer traction |
| Two additional drive wheels / hubs | Motion | Complete the four-wheel set; exact identity requires user confirmation |
| Raspberry Pi 5 16GB kit | Compute | On-board ROS 2 host and dashboard edge controller |
| Raspberry Pi NVMe SSD | Compute | Boot drive and reliable local storage |
| OAK-D S2 | Perception | Ball detection and net-confirmation camera path |
| LiFePO4 12V battery and charger | Power | Mobile power baseline |
| Emergency stop, fuse holder, terminal blocks, wire, ferrules, connectors | Safety / wiring | Power distribution and safety chain |

## Update rule

When a planned part becomes purchased, move it into the first table and keep the
entry focused on role and status. Cost tracking stays out of the wiki.
