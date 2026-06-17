# Project Overview

Grapple Tech is an open-source wearable platform for collecting and analyzing training data from grappling sports. The project combines embedded hardware, firmware, Bluetooth communication, data visualization, and movement analysis.

## Problem

Grappling sports create movement patterns that are difficult for general fitness trackers to understand. Athletes may spend a full round on the ground with intense muscular effort but few steps. They may transition quickly from static pressure to explosive scrambles. They may also need a device that is protected from impact, sweat, mat friction, and accidental contact with training partners.

## Core Idea

A small wearable device records motion and physiological signals during rounds. Data can be streamed over Bluetooth Low Energy or logged locally, then analyzed after training.

Potential measurements include:

- Round start and stop times
- Acceleration and rotation from an IMU
- Heart rate during work and recovery
- Battery state
- Activity labels such as rest, drilling, live rolling, scramble, and recovery

## Target Users

- Grappling athletes who want better training feedback
- Coaches studying round intensity and recovery
- Students learning embedded systems or sports analytics
- Researchers exploring combat-sport movement data
- Makers building open wearable hardware

## Design Principles

- Athlete safety comes first.
- Data should be understandable and portable.
- Hardware should use accessible components.
- Firmware should be modular and easy to test.
- Documentation should help beginners contribute.
- Personal data should stay under athlete control.

## Early Milestones

1. Define the first public data format.
2. Build a basic ESP32 firmware prototype.
3. Log IMU, heart-rate, battery, and round timer data.
4. Create simple analysis scripts for session summaries.
5. Prototype a protected wearable enclosure.
6. Collect sample datasets from controlled, consent-based tests.
