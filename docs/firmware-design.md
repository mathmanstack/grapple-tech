# Firmware Design

The firmware should be modular so developers can test sensors, timing, communication, and logging independently.

## Target Platforms

Early firmware work will focus on ESP32 because of its low cost, integrated Bluetooth Low Energy support, and broad development ecosystem. nRF52 support is also a strong future option for lower-power wearable prototypes.

## Planned Modules

| Module | Responsibility |
| --- | --- |
| IMU driver | Configure accelerometer and gyroscope, read raw samples, apply calibration |
| Heart-rate driver | Read heart-rate data from an onboard sensor or external source |
| BLE service | Advertise device state, stream samples, receive commands |
| Round timer | Track rounds, rest periods, alerts, and session state |
| Battery monitor | Estimate battery percentage and charging state |
| Data logger | Store timestamped samples locally or prepare packets for streaming |
| Haptics | Control vibration alerts for round events |
| Configuration | Store device settings such as sample rate and round length |

## Firmware States

```text
boot -> idle -> recording -> rest -> recording -> sync -> idle
```

Example state behavior:

- `idle`: advertise over BLE and wait for a command.
- `recording`: collect sensor samples and attach the current round ID.
- `rest`: continue tracking heart rate and recovery.
- `sync`: transfer stored data to a phone or laptop.

## Sampling Notes

The correct IMU sample rate is still experimental. A starting range of 50 Hz to 100 Hz should capture many movement bursts while keeping storage and battery use manageable.

## BLE Communication

The firmware may expose BLE characteristics for:

- Device information
- Battery percentage
- Session control commands
- Live sensor samples
- Logged file transfer
- Vibration test command

## Reliability Goals

- Keep timing consistent across round transitions.
- Avoid data loss during short BLE disconnects.
- Clearly mark missing or invalid sensor values.
- Make sample timestamps monotonic and easy to align.
- Support a simple debug mode over serial output.
