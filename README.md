# io.github.danieldo_wml.crtanimations
# CRT Animation

A lightweight, customizable old school retro CRT animation.

---

## Table of Contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)

---

## Features

- **Power-On & Power-Off Animations**
  - Authentic vertical-to-horizontal beam collapse and center phosphor dot fade-out.
  - Warm-up brightness ramp and horizontal expansion on power-on.
  - Configurable easing curves and duration.
- **Scanlines & Interlacing**
  - Adjustable scanline density, thickness, and opacity.
  - Optional rolling scanline bar and subtle interlace jitter.
- **Screen Geometry**
  - Barrel distortion (screen curvature) with smooth edge anti-aliasing.
  - Configurable corner rounding and bezel vignette.
- **Color & Phosphor Effects**
  - Chromatic aberration (RGB channel separation).
  - Phosphor bloom/glow and subtle brightness flicker.
  - Optional aperture grille / shadow mask overlay.
- **Signal & Noise Artifacts**
  - Static/snow burst during transitions.
  - Old CRT poweroff wobble.
- **Development**
  - Minimal external dependencies (only needs libxposed libraries for compiling).
  - Real-time parameter updates without restarting the animation.

---

## Prerequisites

- **[Runtime Android API]** `v34.0+`
- **[Vector Frameworks version]** `v2.2+`
- *(Optional)* GPU with shader support for real-time distortion and bloom effects.

---

## Installation

Prebuilt .apk exists in the releases. Download and install apk, then enable in vector with system frameworks.
