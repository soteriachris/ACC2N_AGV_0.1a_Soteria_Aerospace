# ACC2N AGV 0.1a - Soteria Aerospace

A simulated autonomous ground vehicle (AGV) with a 2-axis camera gimbal stabilisation system.

Built and tested in Python using Google Colab.

## What this project does

- Simulates vehicle pitch and roll movement, including realistic wave-like motion from an IMU
- Moves the gimbal in the opposite direction to keep the camera level
- Keeps camera pitch and roll close to 0 degrees while the vehicle moves
- Limits gimbal movement to a safe stop of 30 degrees
- Includes an emergency stop that halts the system
- Tracks final heading, tested at 30 degrees

## Results

The notebook contains 3 simulation graphs:

1. **Gimbal stabilisation** - Vehicle pitch rises to 15 degrees, the gimbal counteracts it, and the camera stays flat at 0 degrees. Emergency stop activates at step 35.
2. **IMU pitch and roll stabilisation** - Camera pitch and roll stay flat at 0 degrees while the vehicle moves.
3. **Realistic IMU gimbal stabilisation** - Vehicle pitch and roll move like waves, the camera stays near 0 degrees, within the 30 degree gimbal limit.

Screenshots of the graphs are uploaded in this repository.

## How to run

1. Download the `.ipynb` notebook file from this repository
2. Open it in Google Colab
3. Run all cells from top to bottom
4. The graphs will be generated automatically

## Status

Version 0.1a - Simulation only. No physical hardware tested yet.

Next steps: real IMU sensor input, servo motor control, and testing on a physical AGV chassis.

## Author

Soteria Chris - Soteria Aerospace
## Demo Video

Watch the simulation walkthrough here: [ACC2N AGV 0.1a Simulation Video](https://drive.google.com/file/d/1Ukw67Zb5zclXRPPwp4SS65r7nCWYpZh7/view?usp=drivesdk)
