# Grapple Tech

Grapple Tech is an open-source wearable fitness tracker platform built for grappling, wrestling, Brazilian jiu-jitsu, and MMA athletes. The project explores how low-cost wearable hardware, embedded firmware, and motion analysis software can help athletes understand training rounds, movement intensity, scrambles, rest periods, recovery, and sensor data from live mat work.

Most consumer fitness trackers are designed for running, cycling, walking, and general wellness. Grappling is different. Athletes spend time on the ground, rotate through awkward body positions, grip and post with the hands, collide with partners, and alternate between calm control and explosive scrambles. Wrist-based step counts and generic workout modes often miss the details that matter in wrestling, BJJ, judo, submission grappling, and MMA training.

Grapple Tech aims to make that problem approachable for students, hobbyists, coaches, engineers, and athletes who want to build better tools for combat sports.

## Project Goals

- Track grappling-specific training sessions and rounds.
- Detect movement intensity, rest periods, scrambles, and recovery windows.
- Collect synchronized IMU, heart-rate, battery, and activity-label data.
- Build low-cost wearable hardware that can survive mat training.
- Provide open data formats and sample datasets for analysis.
- Create tools for visualizing and studying round-by-round performance.
- Encourage safe, transparent, and athlete-controlled data collection.

## Why Not Normal Fitness Trackers?

General fitness trackers are useful, but grappling creates several measurement challenges:

- Step counts do not represent ground movement, guard work, pinning, sprawls, or scrambles.
- Wrist placement can be uncomfortable, unsafe, or inaccurate during grip fighting and posting.
- High-impact contact and mat friction can damage exposed devices.
- Generic calorie and workout models rarely understand rounds, drills, positional sparring, or live rolls.
- Important moments often happen as short bursts of rotation, acceleration, and grip pressure rather than clean repetitive motions.

Grapple Tech focuses on the training context itself: round timers, recovery periods, motion bursts, heart-rate response, and session structure.

## Possible Hardware

The first prototypes may use readily available components:

- ESP32 or nRF52 microcontroller
- IMU sensor, such as a 6-axis or 9-axis accelerometer and gyroscope
- Optical or chest-strap-compatible heart-rate sensor
- Rechargeable LiPo battery
- Bluetooth Low Energy for phone or laptop communication
- Small vibration motor for round alerts
- Protective enclosure designed for compression gear, rash guards, belts, or straps

See [docs/hardware-design.md](docs/hardware-design.md) for early design notes.

## Example Use Cases

- Compare intensity across drilling, positional sparring, and live rounds.
- Mark scrambles and review how often they occur in a session.
- Study heart-rate recovery between rounds.
- Build simple dashboards for coaches or athletes.
- Collect anonymized sample data for student research projects.
- Prototype round timers that vibrate without needing a phone on the mat.

## Repository Layout

```text
grapple-tech/
├── docs/                  Project documentation
├── firmware/              Embedded firmware notes and future source code
├── hardware/              Schematics, PCB, and enclosure design assets
├── software/              Data visualization and analysis tooling
├── datasets/              Sample and future public datasets
└── images/                Project diagrams, photos, and graphics
```

## Project Status

Grapple Tech is in early development. The current repository is a starting scaffold for documentation, data formats, hardware planning, firmware planning, and community collaboration. Hardware designs, firmware source, dashboards, and validated datasets will be added over time.

## Contributing

Contributions are welcome from athletes, coaches, students, embedded developers, data scientists, designers, and hardware builders.

Good first contribution ideas:

- Improve documentation for grappling-specific sensing challenges.
- Suggest sensor modules, battery options, or enclosure materials.
- Add sample analysis notebooks or scripts.
- Create mockups for a training session dashboard.
- Add public-domain or self-collected sample data.
- Review safety considerations for wearable placement.
- Help define activity labels for drills, live rounds, scrambles, and rest.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

## GitHub Topics

Suggested repository topics:

`wearables`, `fitness-tracker`, `grappling`, `wrestling`, `bjj`, `mma`, `esp32`, `nrf52`, `imu`, `ble`, `sports-analytics`, `open-hardware`, `embedded-systems`, `motion-analysis`

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
