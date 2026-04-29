# Roadmap for a synthetic Bashir (a cat)

I have a Nvidia Jetson Orin Nano Super at my disposal. Basic idea is: Jetson Indoor Robot that I would call "Bashir" (in memory of a cat)
- STT + TTS + facial recognition on Nvidia Jetson Orin Nano Super
- Wheeled chassis for indoor navigation, potential further development to have an arm to touch things
- long term possibilities to link to actual business ideas: Skills compound toward future healthcare IoT

## Status (2026-04-29)

- Greenfield repo. No code written yet.
- v0.1 MVP plan drafted and reviewed: [research-bashir-mvp-stack.md](research-bashir-mvp-stack.md).
- Persona drafted: [../docs/persona.md](../docs/persona.md) — Bashir is a cat, not a voice assistant.
- Live BOM: [../docs/bom.md](../docs/bom.md) — target ≈ $335, ceiling $1000.

## Active milestone — v0.1

The bare-minimum demo: Bashir hears his name, recognizes the owner, replies (templated, with a gated Kimi escape hatch), and rolls around on a wheeled chassis. Three weekends of capability work, plus a stitch weekend. Details and weekend-by-weekend phasing in the v0.1 plan.

Locked decisions (from plan reviews): KittenTTS voice `Kiki`, plain Python (no ROS 2 in v0.1), USB conference mic (no ReSpeaker), no Docker runtime, single Python package `bashir/`, Kimi gated behind 5 working templates.

Open decisions: chassis tier (NanoSaur vs Wave Rover vs XiaoR Geek 4WD).

## Deferred (each gets its own plan when it earns the work)

- SLAM / autonomous navigation (where ROS 2 + Nav2 finally pay for themselves)
- Local LLM via NanoLLM, replacing the Kimi escape hatch
- Robotic arm
- Multiple known faces, mood states, time-of-day awareness
- Mobile app, charging dock, multi-room awareness
- Healthcare IoT integrations (the long-term business angle)
