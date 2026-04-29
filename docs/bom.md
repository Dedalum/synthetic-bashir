# Bashir — Bill of Materials

> Live BOM and spend tracker for v0.1. The plan ([../plans/research-bashir-mvp-stack.md](../plans/research-bashir-mvp-stack.md)) targets ~$300–$400 mid-estimate, hard ceiling $1000. Update this doc as parts are bought.

## Status

- **Owned**: NVIDIA Jetson Orin Nano Super 8 GB Developer Kit + stock fan.
- **Bought**: nothing yet.
- **Decided but not ordered**: NVMe SSD, USB Wi-Fi dongle, USB webcam, USB conference mic, powered speaker, barrel-jack PSU.
- **Open**: chassis tier (NanoSaur / Wave Rover / XiaoR Geek 4WD) — see plan, decide before Weekend 3.
- **Skipped**: ReSpeaker Mic Array v2 (driver issues on JetPack 6); Yahboom Rosmaster X3 ($650, blows budget); Waveshare UGV Rover PT (overkill for v0.1).

## Core BOM (chassis-independent)

| Item | Recommendation | Target $ | Vendor | Status |
| --- | --- | --- | --- | --- |
| Compute | Jetson Orin Nano Super 8 GB Dev Kit | $0 | — | ✅ owned |
| Power supply | 5 V / 5 A barrel-jack PSU (third-party fine) | ~$15 | Amazon / Adafruit | ⏳ to buy |
| Boot drive | 256 GB+ NVMe M.2 SSD (M.2 2280, PCIe 3.0) | ~$25 | Amazon / Newegg | ⏳ to buy |
| Wi-Fi | USB Wi-Fi dongle (any 802.11ac, Linux-friendly e.g. TP-Link Archer T2U Plus) | ~$10 | Amazon | ⏳ to buy |
| Camera | USB webcam — Logitech C270 or C920 | ~$25 | Amazon | ⏳ to buy |
| Microphone | USB conference mic — Anker PowerConf S3 / Jabra Speak 410 (used is fine) | ~$50 | Amazon / eBay | ⏳ to buy |
| Speaker | Decent powered speaker (≥ ~5 W, USB or 3.5 mm). **Do not cheap out — the persona depends on it.** | ~$30 | Amazon | ⏳ to buy |
| Cooling | Stock dev-kit fan | $0 | — | ✅ owned |
| Cables / mounting | USB-A cables, dupont jumpers, 3M VHB tape, mounting plate | ~$30 | local / Amazon | ⏳ to buy |
| **Core subtotal** | | **~$185** | | |

## Chassis options (pick one)

| Tier | Item | Approx $ | Pros | Cons |
| --- | --- | --- | --- | --- |
| A | XiaoR Geek 4WD chassis kit + 4 TT motors + L298N (or DRV8833) driver | $30–60 | Cheapest path to motion | We write all motor code; no encoders |
| B | NanoSaur (3D-printed body, custom PCB via PCBWay, micro-motors, OLED eyes) | $100–200 | On-brand cat-sized robot, ROS 2-friendly later | 2–3-weekend subproject; needs 3D print access |
| C | Wave Rover (4WD, metal, ESP32 + JSON-over-serial) | ~$130 | Ships assembled, ESP32 protocol fits Path B Python perfectly, fastest time-to-roll | Looks like a roomba, not a cat |

## Total spend (live)

| | Estimate | Actual |
| --- | --- | --- |
| Core BOM | ~$185 | $0 |
| Chassis (Tier A) | $50 | — |
| Chassis (Tier B — NanoSaur) | $150 | — |
| Chassis (Tier C — Wave Rover) | $130 | — |
| **Total mid-estimate (Tier B)** | **~$335** | **$0** |
| Stretch goal | ≤ $500 | — |
| Hard ceiling | $1000 | — |

Update the "Actual" column as receipts come in.

## Wiring & mounting (TBD)

To be filled out once the chassis tier is locked. Placeholder for:
- Jetson power vs. motor power (separate rails, common ground)
- Mic placement relative to speaker (echo-cancellation alternative since we're not using ReSpeaker AEC)
- Camera mount / field-of-view
- Antenna routing for the USB Wi-Fi dongle (length matters for desk-level cat distances)

## Photos (TBD)

Drop assembly photos here as the build progresses. One photo per major step is plenty.

## What we deliberately did *not* buy

| Item | Why |
| --- | --- |
| ReSpeaker Mic Array v2 | Reproduced "not recognized as input" issues on Orin Nano + JetPack 6. Revisit only if generic USB mic is the v0.1 bottleneck. |
| Intel RealSense depth camera | Overkill for single-camera face rec at 1 m. |
| Yahboom Rosmaster X3 ($650) | Blows the $500 stretch goal; pulls in ROS 2 packages we don't want under Path B. |
| Waveshare UGV Rover PT ($300+) | More capability than v0.1 needs. |
| M.2 E-key Wi-Fi card | USB dongle is one cable instead of an antenna routing project. |
| Lidar / IMU | Phase 5+ concern (Nav2 / SLAM). Not in v0.1. |
| Robotic arm | Roadmap aspiration, not v0.1. |
