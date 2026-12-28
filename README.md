# Additional-Projects
This repository includes additional physical projects that may have not required a repository. Its intention is to showcase my various projects.

https://github.com/user-attachments/assets/a0605b9e-a1be-4449-9274-8d5d3a70094e

# MuJoCo Wheeled Balancing Robot

A real-time physics simulation of a two-wheeled balancing biped built with **Python** and **MuJoCo**. The project implements a state-feedback controller that actively stabilizes the robot's torso pitch like an inverted pendulum while smoothly driving to interactive target positions along the x-axis.

## Overview

Wheeled balancing robots are inherently unstable, non-minimum-phase systems: to move forward toward a target, the robot must first drive its wheels slightly backward to pitch forward, accelerate, and then lean backward in advance to bleed off momentum before stopping.

This simulation models that behavior in MuJoCo using a custom MJCF model (`biped.xml`) and a Python control loop running inside MuJoCo's passive viewer. It allows you to move the target setpoint on the fly, observe real-time recovery from disturbances, and experiment with control gain tuning.

## Features

* **Active Pitch & Position Stabilization:** Uses full state feedback (torso pitch, angular pitch velocity, horizontal position, and linear velocity) to hold an upright posture while tracking arbitrary x-axis setpoints.
* **Interactive Real-Time Controls:** Shift the target location forward or backward along the x-axis during simulation and snap back to the origin at any time.
* **Live Visual Target Indicator:** Dynamically renders a non-colliding marker on the floor directly inside MuJoCo's `viewer.user_scn` so you can see exactly where the robot is tracking and how cleanly it settles.
* **Interactive Disturbance Testing:** Compatible with MuJoCo's built-in viewer perturbation tools (`Ctrl` + right-click drag on the torso) to test balance recovery under external pushes.

## How the Controller Works

At each simulation step, the controller reads the robot's state directly from MuJoCo (`MjData`):

1. **Orientation (`pitch`):** Extracted from the torso body quaternion (`data.body("torso").xquat`) around the y-axis.
2. **Angular Rate (`pitch_dot`):** Read from the torso's rotational velocity (`data.qvel[4]`).
3. **Horizontal State (`robot_x`, `robot_x_dot`):** Read from the base position and linear velocity (`data.qpos[0]` and `data.qvel[0]`).

These four states are combined into a single wheel-torque command:

```text
u = (K_PITCH * pitch) + (K_PITCH_DOT * pitch_dot) - (K_POS * (target_x - robot_x)) - (K_VEL * (0 - robot_x_dot))
