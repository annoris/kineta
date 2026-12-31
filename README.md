<div align="center">
  <img src="./src/assets/svg/logo-kineta.svg" alt="KINETA Logo" width="205" />

  <h1>KINETA — Craft Botanical Sparkling Energy</h1>

  <p>
    <strong>A zero-build, locked-60 FPS editorial beverage showcase powered by native ES Modules, GSAP ScrollTrigger, Lenis smooth scrolling, variable font proximity physics, a pinned 3D editions stack, and momentum-driven stickers.</strong>
  </p>

  <p>
    <a href="https://annorisfdez.github.io/kineta/">
      <img src="https://img.shields.io/badge/Live%20Demo-annorisfdez.github.io%2Fkineta-D8FF00?style=for-the-badge&labelColor=111111" alt="Live Demo" />
    </a>
    &nbsp;
    <a href="https://github.com/annorisfdez/kineta">
      <img src="https://img.shields.io/badge/GitHub-annorisfdez%2Fkineta-00994D?style=for-the-badge&labelColor=111111" alt="GitHub Repository" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/GSAP-ScrollTrigger%20%2B%203D%20Stack-00994D?style=for-the-badge&logo=greensock&logoColor=FFFFFF" alt="GSAP" />
    <img src="https://img.shields.io/badge/Lenis-Single%20Ticker%20Scroll-111111?style=for-the-badge&logoColor=D8FF00" alt="Lenis" />
    <img src="https://img.shields.io/badge/Variable%20Fonts-Roboto%20Flex-9D6BFF?style=for-the-badge&labelColor=111111" alt="Variable Fonts" />
    <img src="https://img.shields.io/badge/Performance-60%20FPS-FF3B1F?style=for-the-badge&labelColor=111111" alt="60 FPS" />
  </p>
</div>

---

<div align="center">
  <a href="https://annorisfdez.github.io/kineta/">
    <img src="./docs/images/kineta-demo.gif" alt="KINETA live 60 FPS interactive walkthrough" width="100%" />
  </a>
  <br />
  <sub><em>Live 60 FPS motion showcase — <a href="https://annorisfdez.github.io/kineta/">open the interactive demo</a>.</em></sub>
</div>

---

## What It Does

**KINETA** is an editorial craft beverage showcase engineered with **zero build tools** and native ES Modules. It delivers instant first-frame painting (zero blocking preloader), quantized **variable-font proximity physics** across giant headlines, a desktop cursor-following photo stack, an interactive Polaroid makers collage, a **pinned 3D perspective editions stack** (*Night Drop*, *Volt Yuzu*, *Solar Mango*), a tilted flavor lineup wired to a pack-builder drawer, momentum-reactive team portraits and stickers, and an 85px cursor image trail in the footer.

---

## What Problem It Solves

Creative consumer websites frequently swing between flat corporate templates and heavy WebGL bundles that stutter on mobile GPUs and require complex build pipelines. **KINETA** solves this by enforcing a strict **60 FPS frame budget**—zero expensive `backdrop-filter: blur()`, cached bounding boxes outside pointer loops, and a single synchronized `gsap.ticker` loop.

---

## Who It's For

- **Direct-to-consumer (DTC) food, beverage, and lifestyle brands** wanting bold editorial art direction that loads fast on both desktop and mobile.
- **Creative frontend developers and motion designers** studying **3D perspective ScrollTrigger stacks**, **variable font proximity hover**, and **elastic momentum physics**.
- **Small studios** looking for zero-build, clean static deployment patterns with custom SVG sticker systems.

---

## Key Features

- **Variable Font Proximity Engine:** Caches character centers on `pointerenter` and modulates `Roboto Flex` weight (`--wght`) in quantized steps of `30` based on Euclidean distance from the cursor.
- **Pinned 3D Perspective Editions Stack:** Transitions the fixed navbar seamlessly to dark obsidian (`#111111`) while advancing *Night Drop*, *Volt Yuzu*, and *Solar Mango* through depth slots (`z: 0`, `-120px`, `-240px`) with tilt liftoff.
- **Cursor-Following Photo Stack:** Cycles smoothly through framed studio photographs every `130px` of desktop pointer travel, shutting down `requestAnimationFrame` automatically when idle.
- **Interactive Polaroid Collage & Flavor Fan:** Multi-depth counter-parallax Polaroids and tilted permanent-lineup cards wired straight into the **Build Your Pack** drawer.
- **Velocity-Reactive Stickers & Portraits:** Measures pointer velocity (`vx`, `vy`) to fling die-cut SVG stickers and team cards with an `elastic.out(1, 0.45)` spring rebound.
- **85px Kinetic Footer Image Trail:** Spawns tilted studio photographs along pointer movement inside the footer CTA with lazy image decoding and automatic DOM cleanup.
- **Zero-Blur 60 FPS Discipline:** Avoids costly blur compositing and layout thrashing across desktop and touch breakpoints.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Core Architecture** | Semantic HTML5, modular CSS3 custom properties, native ES Modules |
| **Motion Engine** | GSAP + ScrollTrigger (pinned 3D stack, spring physics) |
| **Smooth Scrolling** | Lenis synced to a single `gsap.ticker` loop (`lagSmoothing(0)`) |
| **Typography** | Variable `Roboto Flex` paired with `Instrument Serif` |
| **Visual Assets** | 12 studio photographs + 8 custom die-cut SVG stickers & cursors |
| **Hosting** | GitHub Pages (`gh-pages` branch static deployment) |

---

## Live Demo

Explore the live interactive experience here: **[https://annorisfdez.github.io/kineta/](https://annorisfdez.github.io/kineta/)**

**What to try:**
1. Move your cursor across the **giant hero headline** to watch variable font weights flex in real time while the **cursor photo stack** cycles behind your pointer.
2. Scroll into the dark **Editions section** to experience the pinned **3D perspective card stack** (*Night Drop*, *Volt Yuzu*, *Solar Mango*) and automatic navbar inversion.
3. Flick across the **Team portraits and die-cut stickers**, then sweep across the **footer CTA** to trigger the 85px kinetic image trail.

---

## How to Install & Run Locally

### Option 1 — Run the deployed static showcase locally (quickest)

```bash
git clone --branch gh-pages https://github.com/annorisfdez/kineta.git
cd kineta
npx serve .
```

Open the local URL printed in your terminal (typically `http://localhost:3000`).

### Option 2 — Inspect the public showcase repository

```bash
git clone https://github.com/annorisfdez/kineta.git
cd kineta
```

The `main` branch contains this README, the animated demo GIF, all Retina UI captures (`docs/images/`), studio photography (`src/assets/images/`), and SVG stickers (`src/assets/svg/`).

---

## Key Screenshots

### Editorial Hero, Makers Collage & 3D Stack

| Editorial Hero & Variable Headline | Makers Interactive Polaroid Collage |
| :---: | :---: |
| <img src="./docs/images/01-hero-editorial.png" alt="KINETA Editorial Hero Showcase" width="420" /> | <img src="./docs/images/03-intro-makers-collage.png" alt="KINETA Intro Makers Polaroid Collage" width="420" /> |

| Pinned 3D Stack — Night Drop | Permanent Lineup — What We Craft |
| :---: | :---: |
| <img src="./docs/images/04-featured-3d-stack-night-drop.png" alt="KINETA Night Drop 3D Perspective Stack" width="420" /> | <img src="./docs/images/07-flavors-craft-lineup.png" alt="KINETA What We Craft Flavors Lineup" width="420" /> |

### Team Parallax & Mobile Experience

| Asymmetric Team Grid & Stickers | Mobile Responsive Hero (`390×844`) |
| :---: | :---: |
| <img src="./docs/images/08-team-editorial-grid.png" alt="KINETA Asymmetric Team Parallax Grid" width="420" /> | <img src="./docs/images/13-mobile-responsive-hero.png" alt="KINETA Mobile Responsive Hero" width="240" /> |

---

## What I Learned Building It

- **Eliminating layout thrashing in motion code:** Caching element bounding boxes once on `pointerenter` instead of calling `getBoundingClientRect()` inside `pointermove` kept frame times rock-solid.
- **Quantizing variable font hover:** Stepping `--wght` by increments of `30` preserved tactile responsiveness while drastically reducing text rasterization overhead.
- **Idle-stopping animation loops:** Automatically cancelling `requestAnimationFrame` when cursor followers settle keeps laptop fans silent and mobile batteries happy.
- **Safe transform separation:** Keeping base CSS rotations (`-3deg`, `+4deg`) on outer Polaroid wrappers while applying GSAP `x`/`y` parallax to inner nodes prevented awkward angle snaps.

---

## Project Status & Future Improvements

**Current status:** Live, responsive, and deployed on GitHub Pages (`gh-pages`) featuring all interactive motion stages, desktop/mobile layouts, studio photography, and die-cut SVG assets.

**Planned improvements:**
- Expanded **batch-drop archive view** with tasting profiles and availability filters.
- Enhanced **touch gestures** for stepping through the 3D editions stack on phones and tablets.
- Optional **interactive pack-preset sharing** via URL query parameters.
- Dedicated **`prefers-reduced-motion` toggle** inside the navigation drawer for quick accessibility testing.
