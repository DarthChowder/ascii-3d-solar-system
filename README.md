# 🪐 ASCII 3D Solar System Simulation

![ASCII 3D Solar System Banner](screenshots/banner.png)

An interactive, real-time **3D Solar System Simulation** rendered entirely through a custom GLSL ASCII post-processing pipeline in **Three.js**. Designed as a single self-contained HTML application for modern web browsers and **Wallpaper Engine**, featuring procedural star systems, an accurate preset of our own Solar System, five dynamic camera modes, customizable color themes, and a smokey glassmorphic control dock.

---

## 🌐 Live & Wallpaper Engine

* **Wallpaper Engine (Steam Workshop):** [Subscribe on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3849331671)
* **Browser / Live Demo:** Open `index.html` directly in any modern WebGL-capable browser—no build step or server required. For offline usage, ensure that you download the `three.min.js` file as well and is in the same folder as the `index.html` file.

---

## 📸 Screenshots

| Ringed Gas Giant (Brand Teal `#00D9C0`) | Solar Corona & Sunspots (Star Focus) |
| :---: | :---: |
| ![Ringed Gas Giant](screenshots/planet-rings.png) | ![Solar Close-Up](screenshots/star-focus.png) |

| Our Solar System (God's View) | Smokey Glassmorphic Settings Dock |
| :---: | :---: |
| ![God's View](screenshots/gods-view.png) | ![Settings Dock](screenshots/settings-ui.png) |

---

## ✨ Features & Settings Breakdown

The interface starts completely clean—showing only a minimized **ASCII gear icon** in the top-right corner. Clicking it opens a scrollable dock of **six rounded, smokey glassmorphic modals** along the bottom of the screen:

### `[01]` System & Time
* **Time Speed (`0.0x` – `5.0x`)**: Scales orbital velocity, planetary rotation, moon orbits, and asteroid belt motion simultaneously.
* **Pause / Resume & Orbit Lines**: Freeze time in place or toggle elliptical orbital path indicators (`Orbits: ON/OFF`).
* **ASCII Cell Size (`4 px` – `14 px`)**: Dynamically adjusts the character grid resolution from ultra-fine micro-glyphs to bold retro terminal characters.
* **Our Solar Sys / Randomize**:
  * **Default Launch**: Procedurally generates a unique star system with randomized stellar properties, rocky & gas planets, rings, moons, and an optional asteroid belt.
  * **Our Solar Sys**: Loads **Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus, and Neptune** complete with axial tilts, orbital eccentricities, ring systems, moons, and a **800-body instanced Asteroid Belt** between Mars and Jupiter.

### `[02]` Themes
* **Default Brand Theme**: Launches in vibrant **Brand Teal (`#00D9C0`)**, syncing both the 3D WebGL ASCII shader palette and all glassmorphic UI borders, sliders, and highlights.
* **Built-in Presets**: **Brand Teal** (`#00D9C0`), **Terminal Green** (`#00FF66`), **Solar Gold** (`#FFC800`), **Crimson** (`#FF2A6D`), and **Vibrant Blue** (`#00A3FF`).
* **Custom Hue & Hex Input**: Includes a full-spectrum **Hue Slider** and a live `#RRGGBB` hex code input so you can match any desktop setup.

### `[03]` Camera Modes
* **Cinematic**: Smoothly transitions between rule-of-thirds (`2/3rds`) planet close-ups, solar horizon passes, and wide sweeping system vistas.
* **God's View**: Automatically calculates orbital aphelions and field-of-view geometry to frame at least **90% of the entire star system** from above.
* **Star Focus**: Positions a tight `2/3rds` crop along the Sun's turbulent limb and corona while distant planets drift across the background.
* **Planetary**: Shuffles all planets into a randomized tour, slowly orbiting each planet in `2/3rds` framing for **60 seconds** (with a live countdown and manual `Next >` skip button) before gliding to the next world.
* **Free-Cam Override**: Full manual 3D exploration using **`WASD` / `Arrow Keys`** (horizontal movement), **`Shift` / `Ctrl`** (vertical Z/Y elevation), **`Mouse Drag`** (look around), and **`Scroll Wheel`** (flight speed).

### `[04]` Star / Sun
* **Size (`5.0` – `24.0`)**: Adjusts the physical radius of the central star and its atmospheric corona.
* **Turbulence / Activity (`0.1` – `3.0`)**: Controls animated 3D fractional Brownian motion (fBm) convection cells and coronal flare intensity.
* **Sun Spots (`0.0` – `1.0`)**: Adjusts magnetic dark-spot thresholding across the photosphere.
* **Rotational Speed (`0.0` – `2.0`)**: Sets the spin rate of the star.

### `[05]` Planets (System-Wide)
* **Number of Planets (`1` – `12`)**: Dynamically adds or removes planetary bodies in real time.
* **Orbital Spacing (`0.55x` – `2.20x`)**: Expands or compresses orbital semi-major axes across the entire system and asteroid belt.
* **Size Diffusion (`0.20` – `2.20`)**: Scales planetary radii proportionally across the system.
* **Planet Selector**: Pick any planet from the scrollable list—or **click directly on any planet in 3D space** via raycasting—to inspect and override it.

### `[06]` Selected Planet Overrides
* **Planet Type (`Rocky` / `Gas`)**: Switches between cratered continental terrain shaders and banded zonal storm-belt shaders.
* **Size & Rotation Speed**: Override the selected body's radius and spin velocity.
* **Orbit Shape (Eccentricity `0.00` – `0.55`)**: Morphs the orbit from circular to highly elliptical in real time.
* **Rings & Ring Scale**: Toggle multi-band planetary rings with real-time analytical planet-shadow projection.
* **Moons (`0` – `6`)**: Procedurally generates orbiting satellites scaled to the parent planet.
* **Atmosphere & Intensity**: Toggle and tune the sunlit Fresnel atmospheric horizon rim glow.

---

## 🏗️ Architecture & Technology Used

This project is built with **zero external frameworks or bundlers**, keeping everything inside a single portable HTML file for effortless browser execution and Wallpaper Engine compatibility:

* **Three.js (`r128`)**: Core 3D scene graph, perspective camera controller, raycasting for 3D planet selection, and `THREE.InstancedMesh` rendering for the asteroid belt.
* **Custom GLSL Vertex & Fragment Shaders**:
  * **ASCII Post-Processing Pipeline**: Renders the 3D scene into an offscreen `THREE.WebGLRenderTarget`, samples cell luminance and neighbor bloom on a fullscreen orthographic quad, and maps intensity into a procedurally generated `<canvas>` ASCII character ramp (`" .,:;-=+*#%@"`) with subtle CRT scanline modulation.
  * **Procedural Planetary & Stellar Shaders**: Custom 3D value-noise and fBm shaders for solar granulation, sunspots, gas-giant zonal bands, rocky ridges, Fresnel atmospheric scattering, and analytical ray-sphere ring shadows.
* **Vanilla HTML5 / CSS3 Glassmorphism**: Hardware-accelerated `backdrop-filter: blur()` UI dock driven by dynamic CSS custom properties (`--accent`, `--accent-rgb`) and a native `window.wallpaperPropertyListener` hook for Wallpaper Engine.

---

## 👤 About & Credits

* **Created by**: Adam Rolfson on X: [@Rolf_of_the_Son](https://x.com/Rolf_of_the_Son) and on GitHub: [@DarthChowder](https://github.com/DarthChowder). I like to experiment with AI, one shot prompt projects, and create things of all sorts. Rarely use GitHub. My peronal brand color is $\color{00D9C0}{\textsf{Turquoise}}$(#00D9C0).
* **AI Pair-Programming**: Built with architectural, GLSL shader, and UI design assistance from **Gemini**.
* **Inspiration from**: Jacob Treb on X: [@Jacob_Treb](https://x.com/Jacob_Treb)

---

## 📄 License

Distributed under the **MIT License**. Feel free to fork, remix, and build your own procedural universes!
