# ESP32 Firmware

This folder will contain the starter ESP32 firmware for Grapple Tech prototypes.

## Planned Firmware Modules

- **IMU reading**: initialize the motion sensor, apply calibration, and collect acceleration and gyroscope samples.
- **Heart-rate sensor reading**: read heart-rate data from an onboard optical sensor or external compatible source.
- **BLE communication**: advertise the wearable, expose device status, receive session commands, and stream or sync data.
- **Round timer**: manage round length, rest length, round IDs, and session transitions.
- **Battery monitoring**: estimate battery percentage and report low-battery conditions.
- **Data logging**: write timestamped sensor samples to local storage or prepare structured packets for transfer.

## Early Prototype Behavior

The first firmware prototype should:

1. Boot into an idle BLE advertising state.
2. Wait for a start command or physical button event.
3. Start a timed training round.
4. Collect IMU, heart-rate, battery, and round state data.
5. Trigger vibration alerts at round boundaries.
6. Export session data using the repository CSV format.

## Development Notes

The implementation may use Arduino, ESP-IDF, or PlatformIO. The project has not selected a final framework yet, so early examples should clearly document dependencies and board targets.
