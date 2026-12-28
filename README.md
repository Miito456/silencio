<div align="center">

# SILENCIO ® — Visual Languages & 3D Scroll Showcase

**An interactive WebGL self-service digital store study and scroll-choreographed 3D showcase inspired by [silencio.es](https://silencio.es/).**

[![Three.js](https://img.shields.io/badge/Three.js-WebGL-000000?style=flat-square&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![GSAP](https://img.shields.io/badge/GSAP-ScrollTrigger-000000?style=flat-square&logo=greensock&logoColor=white)](https://gsap.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%20Modules-dbdad9?style=flat-square&logo=javascript&logoColor=000000)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Purpose](https://img.shields.io/badge/Purpose-Educational%20Tribute-dbdad9?style=flat-square)](#credits--legal)

</div>

---

> [!IMPORTANT]
> **Attribution & Copyright Notice**  
> This repository is an independent web development study and technical demonstration **inspired by the official [SILENCIO ®](https://silencio.es/) website**.  
> **All rights to the original creative concept, brand identity, visual design, typography, 3D models, audio effects, and editorial photography are reserved exclusively to [Silencio Studio](https://silencio.es/).**  
> This project is maintained strictly for educational, research, and non-commercial demonstration purposes.

---

## Preview

Screenshots captured directly from the original live website at [silencio.es](https://silencio.es/) (desktop viewport `1440×900`):

<p align="center">
  <img src="./docs/screenshots/01-hero.png" alt="SILENCIO ® original website hero section featuring floating 3D digital product packaging behind oversized Neue Haas Grotesk display typography" width="100%" />
  <br />
  <sub><em>Hero section — floating 3D product packaging behind monumental display typography. Source: <a href="https://silencio.es/">silencio.es</a></em></sub>
</p>

| Digital Branding (`#01`) | Visual Languages (`#02`) | Brave Clients & Editorial |
| :---: | :---: | :---: |
| <img src="./docs/screenshots/02-digital-branding.png" alt="Digital Branding 3D beverage can centered inside a nutritional facts product label with barcode" /> | <img src="./docs/screenshots/03-visual-languages.png" alt="Visual Languages 3D snack bag paired with product metadata and live cash-register receipt" /> | <img src="./docs/screenshots/04-store-experience.png" alt="Dark inverted Brave Clients section featuring editorial photography and oversized statement typography" /> |
| <sub>Interactive 3D can framed by a nutritional-facts label, ingredients list, and scannable barcode.</sub> | <sub>3D snack packaging with scroll-synced positioning and a live checkout receipt (`REF: SHH-0001`).</sub> | <sub>High-contrast inverted manifesto band pairing bold display type with editorial photography.</sub> |

---

## Overview & Highlights

This repository brings together two complementary interactive experiences:

### 1. Original Store Experience (`index.html`)
A faithful local study of the *24H Digital Products Self-Service Store* concept from [silencio.es](https://silencio.es/):
- **Real-Time 3D Packaging**: Interactive GLTF/GLB models for the shopping basket (`basket_c.glb`), beverage can (`can_silencio_c.glb`), snack bag (`bolsa_silencio_c.glb`), juice brick (`zumo_silencio_c.glb`), and chocolate bar (`chocolatina_silencio_c.glb`).
- **Studio HDRI Lighting**: Realistic metallic and matte reflections powered by `studio_small_09_1k_low.hdr`.
- **Self-Service Checkout Flow**: Nutritional specification labels, scannable barcodes with red laser feedback, mechanical receipt printing, and synchronized sound effects (`beep.mp3`, `print1.2.mp3`, `print2.1.mp3`).
- **Original Typography**: Served locally with `Neue Haas Grotesk Display Round` (35 Thin & 55 Roman) and `PT Mono`.

### 2. 3D Dynamic Scroll Demo (`coca-cola-scroll.html`)
A standalone scroll-choreographed 3D prototype built with modular ES6 JavaScript to demonstrate product-driven scrolling:
- **Scroll-Bound Choreography**: Powered by **GSAP ScrollTrigger** with `scrub` interpolation — the 3D can descends, rotates 360°, tilts in perspective, shifts laterally beside content blocks, and centers for checkout scanning.
- **PBR Material Calibration**: Tuned metalness and roughness values for both the painted aluminum body and brushed top/bottom lids.
- **Live Telemetry HUD**: Real-time overlay displaying scroll progress (`%`), vertical position (`Y`), rotation (`Y`), and tilt angle (`Z`).
- **Interactive Controls**: One-click texture swap between the **Coca-Cola** wrap and the monochrome **Silencio** finish, plus a laser-scan trigger with audio playback.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **3D Rendering** | Three.js (WebGL), GLTF / GLB (`GLTFLoader`), Studio HDRI Lighting |
| **Animation & Scroll** | GSAP 3, ScrollTrigger |
| **Frontend** | HTML5, CSS3 Custom Properties, Modular Vanilla ES6 JavaScript |
| **Typography** | Neue Haas Grotesk Display Round, PT Mono |
| **Audio** | HTML5 Audio API (`beep.mp3`, receipt printer SFX) |
| **Verification** | Python 3 local HTTP asset test suite (`38` endpoints) |

---

## Project Structure

```text
Silencio/
├── index.html                        # Full Silencio.es digital store reconstruction
├── coca-cola-scroll.html             # Standalone 3D scroll choreography demo
├── package.json                      # Project metadata and npm scripts
├── README.md                         # Documentation, preview, and legal attribution
├── .gitignore                        # Git ignore rules
├── src/                              # Modular ES6 application for the 3D scroll demo
│   ├── App.js                        # Application bootstrap and module orchestration
│   ├── core/
│   │   ├── Config.js                 # Centralized constants, asset paths, and PBR settings
│   │   └── EventBus.js               # Lightweight pub/sub event emitter
│   ├── services/
│   │   ├── AudioService.js           # Safe audio playback and mute controls
│   │   ├── ModelLoaderService.js     # Async GLTF/texture loader with in-memory caching
│   │   └── TelemetryService.js       # Real-time scroll telemetry DOM updater
│   ├── graphics/
│   │   ├── SceneManager.js           # Three.js scene, camera, lighting, and render loop
│   │   └── CanProductModel.js        # 3D can entity with dynamic texture/material swapping
│   ├── animation/
│   │   └── ScrollAnimator.js         # GSAP ScrollTrigger timeline choreography
│   └── ui/
│       └── UIController.js           # UI event bindings, laser scan effect, and toggles
├── models/                           # 3D GLTF (.glb) assets and studio HDRI map
│   ├── basket_c.glb                  # Shopping basket
│   ├── can_silencio_c.glb            # 330 ml beverage can (#01 Digital Branding)
│   ├── bolsa_silencio_c.glb          # Snack bag (#02 Visual Languages)
│   ├── zumo_silencio_c.glb           # 200 ml juice brick (#03 Interactive Websites)
│   ├── chocolatina_silencio_c.glb    # Chocolate bar (#04 Disruptive Comm.)
│   └── studio_small_09_1k_low.hdr    # Studio environment map for Three.js reflections
├── audio/                            # Interactive store sound effects (.mp3)
│   ├── beep.mp3                      # Barcode scanner beep
│   ├── print1.2.mp3                  # Thermal receipt printer sound
│   └── print2.1.mp3                  # Secondary checkout sound
├── img/                              # Vector graphics, textures, photography, and icons
│   ├── icons/                        # Favicons, touch icons, and web manifest
│   ├── coca_cola_wrap.jpg            # Cylindrical wrap texture for the 3D scroll demo
│   └── *.svg / *.jpg                 # Store iconography and editorial imagery
├── fonts/                            # Local webfonts (Neue Haas Grotesk & PT Mono)
├── styles/                           # Design tokens and demo stylesheets
├── docs/
│   ├── STYLE_GUIDE.md                # Visual style reference documentation
│   └── screenshots/                  # Reference captures from silencio.es
├── tests/
│   └── test_suite.py                 # Automated HTTP asset verification suite
└── assets/                           # Production CSS/JS bundles for index.html
```

---

## Getting Started

Because this project loads ES6 modules, WebGL `.glb` models, `.hdr` lighting maps, and audio files, it must be served over HTTP rather than opened directly with `file://`.

### Prerequisites
- **Python 3.x** *(recommended)*, or **Node.js** with `npx`

### Run Locally

```bash
# Clone the repository
git clone https://github.com/Miito456/silencio.git
cd silencio

# Start a local HTTP server (Python)
python -m http.server 3000

# Or via npm
npm start
```

Then open in your browser:
- **`http://localhost:3000`** — Full [silencio.es](https://silencio.es/) store experience *(click **"Click to enter!"** to unlock scrolling and start the 3D choreography)*.
- **`http://localhost:3000/coca-cola-scroll.html`** — Interactive 3D dynamic scroll demo with real-time telemetry and texture switching.

> [!TIP]
> The full desktop 3D canvas in `index.html` activates on viewports wider than `1024px`.

### Run the Test Suite

Verify that every HTML entry point, 3D model, HDRI map, audio clip, font, stylesheet, and ES6 module resolves with HTTP `200 OK` (zero `404` errors):

```bash
python tests/test_suite.py

# Or via npm
npm test
```

---

## Credits & Legal

- **Original Website, Concept, Design & Assets**: © **[Silencio Studio](https://silencio.es/)** — *All Rights Reserved*.
- **Third-Party Trademarks**: *Coca-Cola* imagery used in `coca-cola-scroll.html` is strictly for non-commercial technical demonstration of cylindrical UV texture mapping and PBR rendering.
- **Repository Usage**: Educational and portfolio study only. Not affiliated with, endorsed by, or sponsored by Silencio Studio or The Coca-Cola Company.
