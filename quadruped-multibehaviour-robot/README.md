# Quadruped Multi-Behaviour Robot

A university **group project** to design, build and test a four-legged robotic prototype. The project brought together mechanical design, embedded electronics and robot-control software.

> **Project stage:** Academic prototype and testing-stage evidence. The photos document the CAD concept, assembled hardware and mechanical details. The short bench clips show the robot on a tabletop; they do not establish a sustained walking gait or sensor-triggered obstacle avoidance.

## Prototype

![Assembled quadruped prototype](media/prototype-front.jpg)

The team developed a 3D-printed body and leg mechanisms, with servo actuation and a Raspberry Pi Pico-based control system.

## Design and build

![CAD model of the quadruped assembly](media/cad-assembly.jpg)

![Close-up of a leg mechanism and servo assembly](media/leg-mechanism.jpg)

The project documentation describes a PCA9685 servo driver, ultrasonic sensing and a BH1750 light sensor. These were part of the system design and behaviour work documented by the team.

## My contribution

The team produced the overall robot. The project report records my main contribution in software and control, including locomotion development, hardware/software integration and testing.

I worked on coordinating the robot's leg movements and connecting control behaviour with the integrated hardware. This was collaborative work; the final prototype and project outcome belong to the team.

## Behaviours explored

The team explored servo-based locomotion, obstacle sensing, light-responsive behaviour and wing movement. These are project aims and development areas; the media currently included here is not sufficient to verify each behaviour working end to end.

## Testing evidence and next steps

The available testing clips show the robot supported on a tabletop, with changes in leg posture or movement during bench testing. They are useful development evidence, but they do not demonstrate continuous walking across the floor or autonomous sensor responses.

For a stronger demonstration, record a steady, uninterrupted floor test showing several commanded gait cycles. To evidence sensing, show the sensor stimulus and the robot's response in the same clip.

## Technical summary

- **Platform:** Raspberry Pi Pico
- **Programming:** MicroPython
- **Actuation:** Servo-driven legs, controlled through a PCA9685
- **Sensors described in the project report:** Ultrasonic distance sensing and BH1750 light sensing
- **Build:** 3D-printed quadruped prototype

Component details are summarised from the group project documentation. Add the original source code, wiring/pin map and exact test results here when ready to share them.

## Acknowledgement

This was a team project. This page distinguishes my documented software/control contribution from the shared design, build and testing outcome.
