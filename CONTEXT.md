# CONTEXT (paste this at the start of a new Claude chat)

Last updated: 2026-12-18

## Who I am
- BS + MS in Computer Science.
- ~3 years: ADAS camera software (raw data capture, decoding, image construction, video streaming). C++.
- ~2 years (current): camera diagnostics, image-grabber middleware, working knowledge of camera driver concepts. QNX on a Qualcomm-based ECU. C++.
- Minimal C since college.
- 10 years of photography, long-standing interest in cameras.

## Goal
Interview-ready in 4 to 6 months (target window: April to June 2027) for camera device driver / sensor bring-up roles at SoC companies (NVIDIA, AMD, Tesla and similar; shortlist to be decided later).

## Skills to build
C refresher, Linux kernel modules, I2C, SPI, device trees and overlays, platform/I2C drivers (probe, regmap, GPIO, clocks, regulators), MIPI CSI-2, V4L2, media controller, sub-devices, sensor bring-up.

## Constraints
- 1 to 2 hours per day.
- No proprietary employer information on the public site.

## Hardware I own
- BeagleBone Black Rev C
- FT232RL USB to TTL (serial console, must be 3.3V)
- USB logic analyzer (PulseView / sigrok)
- MPU-6050 (I2C IMU)
- BMP280 (pressure sensor, I2C/SPI)
- 8-channel 10-bit SPI ADC, DIP-16 (likely MCP3008, verify part number)
- NodeMCU V3, 3-relay module, 2 breadboards, jumper wires

## Hardware plan
- Raspberry Pi: borrowed from a friend (model TBD, need it for Month 3 and 4). Use my own microSD card.
- Camera module: buy by end of Month 2. Preferred: IMX219 (Camera Module v2). Check cable for Pi model.

## Plan summary
See `docs/roadmap.md`. One capstone: a V4L2 sensor sub-device driver on Raspberry Pi.

## Portfolio site
MkDocs Material on GitHub Pages. Sections: Notes, Projects, Progress Log, Interview Prep, Photography.
Workflow: I send rough notes, logs and photos; Claude polishes them into pages; I review, commit and push.

## Where I am right now
- Week 0 (Dec 2026): starter repo created. Claude Pro active for about one month.
- Next: push the repo, get the site live, start Month 1 Week 1.

## Open questions
- Which Raspberry Pi model exactly, and for how long can I keep it?
- Target company shortlist.
- Relocation openness.
- Driver role vs hardware role: leaning driver / BSP / ISP software.
