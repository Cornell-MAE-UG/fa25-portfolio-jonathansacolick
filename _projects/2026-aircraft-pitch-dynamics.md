---
layout: project
title: A (How Not to) Crash Course in Flight Dynamics
description: MAE 3260 modeling and PID control of Cessna 172 pitch dynamics in MATLAB and Simulink.
technologies: [MATLAB, Simulink, System Dynamics, Flight Dynamics, PID Control]
---

## A (How Not to) Crash Course in Flight Dynamics

This MAE 3260 project modeled the pitch response of a fixed-wing aircraft and explored how feedback control can make changes in angle of attack more stable and predictable. Our team used a Cessna 172 as the reference aircraft and investigated how horizontal-tail deflection affects pitch.

## Modeling the Aircraft

We represented the aircraft’s rotation about its pitch axis with a nonlinear equation of motion. The model combines pitching moments from the aircraft body and wing, the horizontal tail, and aerodynamic damping. Published Cessna 172 data and XFLR5 simulations informed the aerodynamic coefficients.

To keep the model focused, we assumed constant forward speed and air density, restricted motion to the pitch axis, and treated the aircraft as a rigid body. We implemented the model in MATLAB and Simulink, with tail deflection as the input and angle of attack as the output.

## Open-Loop Response

At the modeled trim condition, a horizontal-tail deflection of about 1.53° held the angle of attack at 0°. A 1° step change in tail deflection produced a stable but underdamped open-loop response, with about 33.5% overshoot. That overshoot matters near the aircraft’s stall angle, where a large transient could be unsafe.

Because the pitching-moment model is nonlinear, we linearized it at 32 equilibrium angles of attack and compared the resulting frequency responses with 3D Bode plots. Across the modeled range, the systems were stable and underdamped.

## Closed-Loop PID Control

We added a PID feedback controller with a saturation block to represent the horizontal-tail deflection limits. For a commanded change from 0° to 15° angle of attack, the selected gains were:

- Proportional gain: $K_P = 0.15$
- Integral gain: $K_I = 0.6$
- Derivative gain: $K_D = 0.02$

The tuned response had a 10–90% rise time of about 4.2 seconds. The controller was designed to reduce overshoot and steady-state error while keeping the maneuver smooth and avoiding excessive tail deflection.

## My Contribution

I derived the pitch-dynamics equations of motion, established the open-loop model, and identified reasonable parameter values. I also worked with my teammate Eric Luo on the shared modeling assumptions and comparisons between open-loop behavior and P, PD, and PID control.

## What I Took Away

The project connected differential-equation modeling, transfer functions, stability, Bode plots, and PID tuning in one physical system. It also showed why a single linear model is not enough when the aircraft’s aerodynamic response changes with angle of attack.

[Read the final group report](https://docs.google.com/document/d/17uW-fOrWr6fNUmjuTCuic4yYARz3BAfH/edit).
