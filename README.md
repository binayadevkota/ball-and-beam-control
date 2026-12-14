# Ball-and-Beam Control in MATLAB

This project models a ball-and-beam system and compares two
state-feedback controllers: pole placement and a linear quadratic regulator (LQR).

The simulation starts with the ball 2 cm from the center. In open loop, the
ball moves away from the center. Both controllers stabilize the linearized
model. With the selected settings, LQR returns the ball faster with a small
undershoot, while pole placement returns it more gradually without crossing
the center.

## How to run

Open `ball_and_beam_control.m` in MATLAB and click **Run**.
The controller design uses MATLAB's Control System Toolbox.
