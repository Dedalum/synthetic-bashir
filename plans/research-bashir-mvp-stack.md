# Research: Bashir MVP Stack & Tooling

> Status: research plan, no code yet. Implements the bare-minimum slice of [roadmap.md](roadmap.md). Drafted 2026-04-29; revised after user input (KittenTTS, plain Python, < $1000 budget, Kimi escape hatch); revised again after a 3-reviewer pass (DHH / Kieran / simplicity) — collapsed services into one Python program, dropped Docker as runtime, replaced SLA-style acceptance criteria with a smoke test, and pulled the cat persona to the front.

## Overview

Bashir is a synthetic indoor **cat**-robot built on an NVIDIA Jetson Orin Nano Super (8 GB, 67 TOPS sparse INT8 in Super Mode). The roadmap names four MVP capabilities — STT, TTS, facial recognition, wheels — plus aspirational extensions (arm, healthcare IoT) that are explicitly **out of scope**.

Goal of v0.1: get from greenfield (the repo currently contains only `plans/roadmap.md`) to a fun, demonstrable cat-robot in a few weekends, on one Jetson, with a single Python program, for **well under $1000** in additional hardware.

## Definition of MVP (the cut-line)

**v0.1 must do, end-to-end, in your living room:**
- Hear "Bashir" → meow + listen.
- Transcribe a short utterance and reply (templated; or — when a Wi-Fi-gated escape hatch is unlocked — fall through to a remote LLM).
- Recognize you (the owner) at ~1 m vs. an unknown person.
- Drive forward / backward / turn from a keyboard or web pad.
- Idle when nothing is happening — like a cat does.

**Not in v0.1 (each gets its own plan when needed):** SLAM / autonomous navigation, robotic arm, local LLM, multi-room awareness, charging dock, mobile app, healthcare IoT, anything cloud-sync. A *remote* LLM call (Kimi) is allowed but only as a gated escape hatch, see below.

## Persona — Bashir is a cat, not a voice assistant

The roadmap's first line is "in memory of a cat." That's the brief. Without explicit persona work, Bashir drifts into "Alexa on wheels." The persona is the cheapest, biggest fun-per-effort lever in this project.

Drafted in [`docs/persona.md`](../docs/persona.md). Headline:

- **Voice register**: short utterances (3–8 words). KittenTTS voice **`Kiki`** is committed; override candidates if Kiki sounds wrong on the speaker are `Luna`, `Rosie`, `Leo`. No deep / authoritative voices — that breaks the cat.
- **Non-verbal vocabulary**: meow / chirp / trill / purr / hiss live in `sounds/` as real cat audio (do not synthesize meows from KittenTTS). The state machine should reach for `bashir/sounds.py` before `bashir/tts.py` whenever a sound will do.
- **Idle behaviors**: `bashir/prowl.py` runs after 30 s of silence — small head turns toward the last seen face, occasional chirp, jittered intervals so it never feels like a script.
- **Things Bashir notices**: owner enters frame, sustained eye contact, unknown person, wake-without-follow-up, sustained silence. Each is a state-machine trigger.

This frames v0.1's wow-moment: "Bashir sees me walk in, turns to face me, meows, then says hello." Not "Bashir transcribed a sentence."

## Stack

Picks are committed. No "alternative" column, no "Plan B is one container swap" — when a swap is needed it's a new plan.

| Layer | Pick | Source |
| --- | --- | --- |
| OS / SDK | **JetPack 6.2.2** (Jetson Linux 36.5, Ubuntu 22.04, CUDA 12.6, TensorRT 10.3) | [JetPack 6.2.2 release notes](https://jetsonhacks.com/2026/02/06/jetpack-6-2-2-for-jetson-orin/) |
| Boot | NVMe SSD, 256 GB+ | [Jetson AI Lab setup](https://www.jetson-ai-lab.com/tutorials/initial-setup-jetson-orin-nano/) |
| Runtime | **Native venv on the Jetson.** No Docker, no `compose`. Use [dusty-nv/jetson-containers](https://github.com/dusty-nv/jetson-containers) only as a *recipe source* to figure out which `pip` / `apt` lines to copy. | reviewer consensus |
| Process model | **One Python program** (`python -m bashir`) with asyncio tasks for mic/STT, vision, chassis, idle loop. Swappable via module imports, not IPC. | reviewer consensus |
| STT | **whisper.cpp with CUDA**, `base.en` model, run as a sidecar binary the Python process talks to over a socket | [Thomas Thelliez whisper.cpp guide](https://thomasthelliez.com/blog/run-whisper-cpp-with-cuda-on-jetson-orin-nano-super/) |
| TTS | **KittenTTS** — 25 MB, ONNX, CPU-friendly via NEON SIMD on aarch64. Voice ID committed in `docs/persona.md`. | [KittenML/KittenTTS](https://github.com/KittenML/KittenTTS) |
| Wake word | **openWakeWord**. Custom "Bashir" model trained from a few samples. Push-to-talk fallback during dev. | [openWakeWord](https://github.com/dscripka/openWakeWord) |
| Face recognition | **`face_recognition`** (dlib). One library, one enrollment script, done. | [Qengineering reference](https://github.com/Qengineering/Face-Recognition-Jetson-Nano) |
| Sounds | A small `sounds/` library of meow / chirp / purr WAVs. Played by the same audio output path as TTS. | persona |
| Reply logic | Hand-written **state machine** + a starter command set of ~10 utterances (see below). | — |
| Remote LLM | **Kimi K2.6** as an escape hatch, gated behind 5 working templates (see below). OpenAI-compatible API; budget cap on Moonshot dashboard. | [Kimi platform](https://platform.moonshot.ai/), [pricing](https://platform.kimi.ai/docs/pricing/chat) |
| Networking | **USB Wi-Fi dongle** (~$10). M.2 + antennas adds time, not capability for v0.1. | reviewer call |
| Microphone | **USB conference mic** (Anker / Jabra / generic). ReSpeaker Mic Array v2 has driver issues on Orin Nano + JetPack 6 — skipped. | [Seeed forum thread](https://forum.seeedstudio.com/t/respeaker-usb-mic-array-v2-0-not-recognized-by-jetson-boards/276804) |
| Speaker | A *decent* small powered speaker — not the $5 minimum. The persona dies on a cursed-sounding meow. | reviewer call |
| Cooling | Stock dev-kit fan | — |

## Why plain Python, not ROS 2

Three real reasons (lead with these — don't pretend it's about AI agents writing code):

1. **ROS 2 colcon + Ubuntu 22.04 + JetPack version dance is a known multi-weekend tarpit.** It's the single biggest yak-shave waiting in the Jetson hobby ecosystem.
2. **v0.1 has zero capabilities that ROS 2 buys you** — no Nav2, no SLAM, no multi-robot, no message bus needed for four loops on one box.
3. **The migration cost is honestly low.** `pyserial` → motor board still works inside a ROS 2 node later if Phase 5 ever wants Nav2. Path B doesn't waste code.

## Templated command set (Phase 4 done-criterion)

The 10 utterances v0.1 must handle. Anything outside this set is either ignored or — once the gate is open — sent to Kimi.

| Trigger | Bashir's response |
| --- | --- |
| Wake word "Bashir" alone | Meow + camera looks for owner |
| "Bashir, hello" / "hi" | Greet by owner name (or generic meow if face is unknown) |
| "Bashir, who are you?" | "I'm Bashir, a synthetic cat" (or just a long meow) |
| "Bashir, come here" | Turn toward sound source + roll forward briefly |
| "Bashir, stop" / "no" | Stop motors + chirp |
| "Bashir, look at me" | Turn chassis toward the most recently seen face + meow |
| "Bashir, go to sleep" | Enter idle/prowl with reduced motion + occasional purr |
| "Bashir, wake up" | Exit idle, alert posture, meow |
| Wake but no follow-up | Stay alert for 5 s, then return to prowl |
| Face seen, no wake | Soft chirp at most once per minute (cat-curious, not annoying) |

## Kimi escape hatch — gated, not the default

Kimi is **stubbed in Phase 4**, **not** wired into the demo path until five templated replies above work end-to-end. Why:

- Templates are the v0.1 promise; if the cloud call shoulders the conversation, the offline personality dies.
- Cats don't need an LLM to be charming. The cloud call should feel like Bashir noticing something through an open window — occasional, intriguing, opt-in.

When the gate is open, Kimi receives **only**: the transcribed user utterance + a one-line persona prompt + the last bot reply. Never audio, never face encodings, never image data. Spelled out in the README so it can't drift.

## Architecture (v0.1)

```mermaid
flowchart LR
    Mic[USB Mic] --> Audio[audio.py<br/>capture + VAD]
    Audio --> WW[openWakeWord]
    WW --> STT[stt.py → whisper.cpp]
    STT --> Inst[instincts.py<br/>state machine + templates]
    Inst -- template --> TTS[tts.py → KittenTTS]
    Inst -- non-verbal --> Sounds[sounds.py<br/>meow / chirp / purr]
    Inst -- gate open + miss --> Kimi[kimi.py stub]
    TTS --> Spk[Speaker]
    Sounds --> Spk
    Kimi --> TTS

    Cam[USB Webcam] --> Vis[vision.py<br/>face_recognition]
    Vis --> Inst

    Joy[Keyboard / web pad] --> Chs[chassis.py<br/>pyserial → motor board]
    Inst --> Chs
    Inst -. idle .-> Prowl[prowl.py<br/>idle loop]
    Prowl --> Chs
    Prowl --> Sounds
```

All boxes are **modules in the same package**, not separate processes. Three asyncio loops: audio (mic → wake → STT → instincts), vision (camera → face → instincts), prowl (when no other event for N seconds).

### Repo layout

```
synthetic-bashir/
├── plans/                     # this file lives here
├── bashir/
│   ├── __main__.py            # python -m bashir
│   ├── audio.py               # mic capture, VAD, speaker IO
│   ├── stt.py                 # whisper.cpp client
│   ├── tts.py                 # KittenTTS wrapper
│   ├── sounds.py              # meow / chirp / purr playback
│   ├── vision.py              # face_recognition loop
│   ├── chassis.py             # pyserial motor driver
│   ├── prowl.py               # idle behavior loop
│   ├── instincts.py           # state machine + templates
│   └── kimi.py                # gated remote LLM stub
├── docs/
│   ├── persona.md             # voice register, behaviors, what Bashir notices
│   └── bom.md                 # actual hardware, photos, wiring
├── sounds/                    # meow.wav, chirp.wav, purr.wav, …
├── faces/                     # owner encodings (gitignored)
├── scripts/
│   ├── setup_jetpack.sh       # one-shot bring-up
│   └── enroll_face.py
├── tests/
│   └── smoke_e2e.py           # the one acceptance test
├── .env.example               # KIMI_API_KEY=, SSID=, …
└── README.md
```

## Hardware BOM

Live tracker in [`docs/bom.md`](../docs/bom.md); summary below. Total target: **~$300–$400**. Hard ceiling: $1000.

| Item | Pick | Cost |
| --- | --- | --- |
| Compute | Jetson Orin Nano Super 8 GB Dev Kit | $0 (owned) |
| Power | 5 V / 5 A barrel-jack PSU | ~$15 |
| Boot drive | 256 GB+ NVMe M.2 SSD | ~$25 |
| Wi-Fi | USB Wi-Fi dongle | ~$10 |
| Camera | USB webcam (Logitech C270 or similar) | ~$25 |
| Microphone | USB conference mic (Anker / Jabra) | ~$50 |
| Speaker | Decent powered speaker — don't cheap out, the persona depends on it | ~$30 |
| Chassis | **Open decision** — see below | ~$50–$200 |
| Cables / mounting / misc | — | ~$30 |
| **Estimated total** | | **~$245–$385** ✅ |

### Chassis options (open decision)

Three viable tiers; you've chosen to keep this open. The plan stays neutral until you pick.

| Tier | Pick | Approx. cost | Character | Cost in time |
| --- | --- | --- | --- | --- |
| A | XiaoR Geek 4WD chassis + TT motors + L298N driver | $30–$60 | Bare-bones rolling platform | We write all motor code from raw PWM. ([Amazon](https://www.amazon.com/Robot-Chassis-Motor-Arduino-Raspberry/dp/B07F759T89)) |
| B | **NanoSaur** (3D-printed) | ~$100–$200 | The on-brand pick — it *is* a desk-cat-sized robot, designed for Orin Nano family, active 2025–2026 | The chassis is a 2–3-weekend project on its own (PCBWay turnaround + 3D-print + assembly). ([nanosaur.ai](https://nanosaur.ai/), [BOM](https://nanosaur.ai/make/bill-of-materials/), [Hackster review](https://www.hackster.io/dirksavage88/is-the-nvidia-nanosaur-worth-building-in-2025-8c2364)) |
| C | **Wave Rover** (4WD, metal, ESP32 with JSON-over-serial) | ~$130 | Looks more like a roomba than a cat, but ESP32 protocol is a perfect fit for Path B | Ships assembled. Fastest time-to-roll. ([PiShop](https://www.pishop.us/product/wave-rover-4wd-mobile-robot-chassis-full-metal-body-onboard-esp32-module/)) |

Excluded: Yahboom Rosmaster X3 (~$650, blows the budget), Waveshare UGV Rover PT (~$300+, more capability than v0.1 needs).

## Phasing — three weekends, then stitch

**Weekend 1 — First meow.** Flash JetPack 6.2.2, NVMe boot, USB Wi-Fi, USB mic, USB speaker, USB webcam. Stand up `bashir/` package with `audio.py` + `tts.py` + `sounds.py`. End state: spacebar push-to-talk → Bashir meows or speaks a hardcoded greeting. **No wake word, no STT, no chassis yet.** This is the "first meow, not first transcription" phase. (Order chassis components and 3D-print PCBs at the start of this weekend so lead times don't block anything later.)

**Weekend 2 — Ears and eyes.** `stt.py` + whisper.cpp working from inside `bashir/`. `vision.py` + `face_recognition` enrollment + identification. End state: speak → see transcription → hear reply; camera labels you "owner" or stranger as "unknown" in real time, in the same Python process.

**Weekend 3 — Wheels.** Assemble chassis. `chassis.py` over `pyserial` (or PWM, depending on tier). Keyboard teleop. End state: arrow keys move the robot.

**Weekend 4+ — Stitch and polish.** Wake word + `instincts.py` state machine + the 10 templates + `prowl.py` idle loop. Once 5 templates pass, **unlock** the Kimi escape hatch in `kimi.py`. End state: the demo described in "Definition of MVP" — Bashir notices you walk in, turns, meows, says hello, responds to "come here," and idles like a cat between events.

## Acceptance criteria

No SLAs. Two gates:

1. **Smoke test:** `python -m bashir` followed by `python tests/smoke_e2e.py` exercises wake → STT → templated reply → TTS once, end-to-end, on the real hardware. Passes or it doesn't.
2. **Demo gate:** A 30-second video / GIF in the README showing Bashir noticing the owner, meowing, replying to "Bashir, come here," and idling. If the GIF is fun to watch, v0.1 ships.

Plus three plain-English quality gates:
- Reproducible bring-up: a fresh Jetson + `scripts/setup_jetpack.sh` gets to "first meow" in under an hour.
- No secrets in git (`faces/`, `*.env`, Kimi key all gitignored).
- README has a "known limitations" section listing what's deferred.

## Risks

| Risk | Mitigation |
| --- | --- |
| 3D-print / chassis lead time | Order at start of Weekend 1; Weekends 1–2 don't need wheels. |
| KittenTTS voice character mismatch | Persona doc commits to a voice ID; non-verbal sounds carry the cat-ness when the voice can't. |
| Mic acoustics on a moving chassis | Echo from own speaker + motor noise will hurt wake-word FP rate. Mount mic away from speaker; consider a hardware mute when motors fire. |
| Cheap speaker kills the persona | Don't buy the $5 one. ~$30 is the line. |
| Concurrent-load power budget | whisper + TTS + face-rec + motors at once on a battery-powered chassis can brown-out a small NanoSaur battery. Bench-test on AC first; size the battery only after measuring draw. |
| Wi-Fi tail latency to Kimi (EU → Moonshot) | Kimi is gated behind 5 templates and is opt-in per turn. Local path always works. |
| Sending PII to Kimi | `kimi.py` payload is text-only (utterance + persona + last reply). Spelled out in README. |
| Thermal throttle in Super Mode | `jtop` open during dev; fall back to `MAXN` (15 W) if a workload won't stay cool. |
| ROS 2 nostalgia / scope creep | Path B is enforced by this plan. ROS 2 is a Phase 5+ decision when (if) Nav2 lands. |
| The chassis becomes the project | If you pick NanoSaur (Tier B), accept this is a 2–3-weekend subproject and budget accordingly. Tier C avoids it. |
| Scope creep into LLM / SLAM / arm | Cut-line is enforced; new capability = new plan file. |

## Open Decisions

Just one left:

1. **Chassis tier**: NanoSaur (on-brand cat, but the chassis *is* a multi-weekend subproject) vs Wave Rover (ships assembled, fastest to roll, less cute) vs XiaoR Geek (cheapest, most DIY). Decide before Weekend 3 starts; Weekends 1–2 are unaffected.

Closed by previous turns:
- TTS: **KittenTTS** locked.
- Middleware: **plain Python (Path B)** locked.
- Microphone: **USB conference mic** locked.
- Kimi: **stubbed and gated behind 5 working templates** before it can fire in the demo.
- Persona work: **all of it** — `docs/persona.md`, committed voice ID, `sounds/` library, `prowl.py` idle loop, "first meow" Phase 1 reframing.

## References

### Platform
- [JetPack SDK 6.2 product page](https://developer.nvidia.com/embedded/jetpack-sdk-62)
- [JetPack 6.2.2 release notes (JetsonHacks, Feb 2026)](https://jetsonhacks.com/2026/02/06/jetpack-6-2-2-for-jetson-orin/)
- [Initial Setup Guide for Jetson Orin Nano Developer Kit (Jetson AI Lab)](https://www.jetson-ai-lab.com/tutorials/initial-setup-jetson-orin-nano/)
- [dusty-nv/jetson-containers](https://github.com/dusty-nv/jetson-containers) — used as recipe source only, not as runtime

### Voice (STT / wake / TTS / sounds)
- [whisper.cpp + CUDA on Jetson Orin Nano Super (Thomas Thelliez)](https://thomasthelliez.com/blog/run-whisper-cpp-with-cuda-on-jetson-orin-nano-super/)
- [openWakeWord](https://github.com/dscripka/openWakeWord)
- [KittenML/KittenTTS](https://github.com/KittenML/KittenTTS)
- [devnen/Kitten-TTS-Server](https://github.com/devnen/Kitten-TTS-Server) — reference if a server wrapper is wanted later
- Piper TTS — kept here as a one-line fallback if KittenTTS quality fails: [Thomas Thelliez Piper guide](https://thomasthelliez.com/blog/running-piper-tts-on-nvidia-jetson-orin-nano-with-low-latency/)

### Vision
- [Qengineering/Face-Recognition-Jetson-Nano](https://github.com/Qengineering/Face-Recognition-Jetson-Nano)
- [Face recognition on Jetson Orin Nano dev kit (NVIDIA forums)](https://forums.developer.nvidia.com/t/face-recognition-on-jetson-orin-nano-developer-kit/350135)

### Chassis options
- [NanoSaur](https://nanosaur.ai/) · [BOM](https://nanosaur.ai/make/bill-of-materials/) · [GitHub](https://github.com/rnanosaur/nanosaur) · [Hackster "is it worth building in 2025"](https://www.hackster.io/dirksavage88/is-the-nvidia-nanosaur-worth-building-in-2025-8c2364)
- [Wave Rover (PiShop)](https://www.pishop.us/product/wave-rover-4wd-mobile-robot-chassis-full-metal-body-onboard-esp32-module/)
- [XiaoR Geek 4WD chassis (Amazon)](https://www.amazon.com/Robot-Chassis-Motor-Arduino-Raspberry/dp/B07F759T89)

### Mic (skipped, kept for posterity)
- [ReSpeaker Mic Array v2 not recognized on Jetson (Seeed forum)](https://forum.seeedstudio.com/t/respeaker-usb-mic-array-v2-0-not-recognized-by-jetson-boards/276804)

### Remote LLM (gated escape hatch)
- [Moonshot AI / Kimi platform](https://platform.moonshot.ai/) · [Kimi pricing docs](https://platform.kimi.ai/docs/pricing/chat)
