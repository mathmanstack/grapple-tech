# Hardware Design

This document describes the early hardware direction for Grapple Tech. The goal is to create a wearable device that is low-cost, durable, and safe enough to prototype around grappling training.

## Candidate Components

| Component | Purpose | Notes |
| --- | --- | --- |
| ESP32 or nRF52 | Main microcontroller | BLE support, low cost, broad community support |
| IMU sensor | Motion tracking | 6-axis accelerometer and gyroscope is a practical starting point |
| Heart-rate sensor | Physiological effort | Optical sensors are convenient; chest strap integration may be more accurate |
| LiPo battery | Portable power | Must include charging and protection circuitry |
| BLE radio | Wireless communication | Used for session control, live data, and configuration |
| Vibration motor | Athlete feedback | Round start, round end, or interval alerts |
| Protective enclosure | Safety and durability | Should reduce hard edges, snag points, and direct impact exposure |

## Wearable Placement

Possible locations include:

- Upper arm sleeve
- Compression shirt pocket
- Waistband or belt-mounted pod
- Rash guard insert
- Chest strap module

Wrist placement may be less suitable for grappling because hands and wrists are used for gripping, framing, posting, and defending submissions.

## Safety Requirements

- No sharp edges or exposed hard corners.
- No loose straps that can catch fingers or toes.
- No rigid protrusions that can injure a partner.
- Battery should be protected from compression and puncture.
- Enclosure should tolerate sweat and cleaning.
- Device should be removable before hard sparring if safety is uncertain.

## Prototype Architecture

```text
IMU sensor ─┐
            ├── Microcontroller ── BLE ── Phone/Laptop
HR sensor ──┘          │
                       ├── Battery monitor
                       ├── Flash or SD logging
                       └── Vibration motor
```

## Open Questions

- Which body placement produces the most useful signal for scrambles?
- Is local logging required, or is BLE streaming enough for early prototypes?
- What enclosure materials are safest under pressure and impact?
- How should heart-rate data be collected when optical sensors are unreliable?
- What is the minimum battery life for a typical training session?
