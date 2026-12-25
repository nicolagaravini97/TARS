# TARS – an Arduino replica of the robot from *Interstellar*

A walking replica of TARS, built as a high school project. It moves on crank mechanisms driven by servos, measures distance with infrared sensors and uses an inertial measurement unit to time its steps.

<p align="center">
  <img src="media/20160704_213355%20(1).jpg" alt="The finished TARS robot" width="400">
</p>

## Features

- Walking gait driven by six servos and LEGO Technic crank linkages
- Infrared distance sensing to decide how long to walk before changing phase
- Tilt feedback from the IMU to synchronise the transition steps
- Chassis made of wood, LEGO Technic and 3D-printed parts

<div align="center">
  <video src="https://github.com/user-attachments/assets/23b700dc-b42d-42f7-aab3-8fb73a493eee" width="400" controls></video>
</div>

## Hardware

| Component | Details |
|---|---|
| Controller | Arduino board |
| Actuators | 6 servo motors |
| Distance | 2 analog infrared sensors |
| IMU | SparkFun LSM9DS1 (accelerometer, gyroscope, magnetometer), I²C |
| Structure | Wooden shell, 3D-printed parts, LEGO Technic linkages |

### Wiring

| Signal | Arduino pin |
|---|---|
| Servos S1, S2 (leg swing) | D3, D5 |
| Servos S3, S6 (lateral lift) | D6, D11 |
| Servos S4, S5 (central lift) | D9, D10 |
| IR sensor 1 | A0 |
| IR sensor 2 | A2 |
| IMU SDA / SCL | Board I²C pins |

## How it works

1. **Startup:** the servos move to their rest positions and, after 2 seconds, the robot performs an initial step.
2. **Walking:** it repeats a gait cycle while the reading of IR sensor 1 is above the threshold (100).
3. **Transition:** `step1()` waits for the body to reach the expected tilt (about +0.30 g on the Z axis), then moves into the next phase.
4. **Second walking phase:** the same logic runs with IR sensor 2, followed by `step2()` (about −0.30 g).

The magnetometer is configured in the sketch, but the current code does not read it: step timing relies on the accelerometer only.

## Getting started

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Install the **SparkFun LSM9DS1 IMU** library from the Library Manager.
3. Open `TARS/TARS.ino`, select your board and port, and upload.

The servo angles are calibrated for this specific build. If you replicate it, check them with the linkages disconnected first to avoid stalling the servos.

The sketch was written for the library version available at the time; newer releases may require changes to the IMU setup.

## Build gallery

![Construction stages](media/WorkInProgress.jpg)

| Electronics | Servo linkages |
|---|---|
| ![Electronics](media/IMG_20260821_211909705.jpg) | ![Linkages](media/IMG_20260821_211922470.jpg) |

## Possible improvements

- Use the magnetometer for heading control
- Replace blocking `delay()` calls and waiting loops with a non-blocking state machine

## Disclaimer

This is a non-commercial fan project. TARS and *Interstellar* belong to their respective owners.
