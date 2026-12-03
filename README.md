# 🌸 Living 3D WebGL Flower

<p align="center">
  <img src="./public/banner.jpg" alt="Living 3D WebGL Flower Banner" width="100%">
</p>

<p align="center">
  <b>Bloom. Sway. Shimmer. Breathe. ✨</b>
</p>

<h1 align="center">Living 3D WebGL Flower</h1>

<p align="center">
  <a href="#"><img src="https://img.shields.io/badge/Status-Active-success?style=for-the-badge"></a>
  <a href="#"><img src="https://img.shields.io/badge/Performance-60%20FPS-blue?style=for-the-badge"></a>
  <a href="#"><img src="https://img.shields.io/badge/Engine-Raw%20WebGL-purple?style=for-the-badge"></a>
  <a href="#"><img src="https://img.shields.io/badge/Dependencies-Zero-orange?style=for-the-badge"></a>
</p>

<p align="center">
  <b>Interactive • Real-Time • Generative Botanical Art ⚡</b><br>
  Developed by <a href="https://amitdas.site">Amit Das</a>
</p>

---

## 🚀 Overview

**Living 3D WebGL Flower** is an interactive, real-time generative 3D artwork built in a single self-contained HTML file using raw **WebGL** and custom **GLSL shaders**—with zero external libraries or build steps.

The scene procedurally sculpts a luminous bouquet of **Stargazer Lilies** from over **370,000+ 3D point-cloud particles**, delicate swaying petal-edge filaments, and ethereal silk-like connecting threads floating in deep space. Driven by a multi-layered 3D trigonometric flow field on the GPU, the entire bouquet breathes, ripples, and shimmers organically while responding smoothly to your cursor.

---

## ✨ Features

### 🌺 Procedural 3D Botanical Sculpture

- **3 Full-Bloom Stargazer Lilies** with layered inner and outer petals, ruffled margins, crimson-to-pink gradients, golden nectar throats, deep crimson spots, and detailed stamens, anthers, and pistils
- **1 Drooping Wilted Lily** with warm amber-pink tones and softer curvature for organic botanical contrast
- **1 Ribbed Unopened Bud** with subtle longitudinal ridges and fine glowing edge hairs
- **5 Quadratic-Bézier Stems & 5 Curved Leaves** anchored to a shared root with directional diffuse shading
- **Deterministic Seeded PRNG** ensuring the exact same sculptural arrangement on every load

### 🌊 GPU-Driven Living Motion

- **Multi-Layered 3D Flow Field** in the GLSL vertex shader for slow organic breathing and fine surface ripples
- **Sparkle & Grain Shimmer** with per-particle phase offsets and luminous highlight grains
- **Animated Petal-Edge Filaments** that sway and pulse gently along the borders of petals, leaves, and buds
- **Ethereal Cross-Connecting Threads** (up to 6,000 alpha-blended `gl.LINES`) weaving softly behind the petals for atmospheric depth

### 🖱️ Interactive Controls & Responsive Rendering

- **Smooth Pointer / Mouse Parallax** that gently orbits and tilts the 3D bouquet on cursor movement with damped interpolation
- **Instant Pause & Resume** via the `Space` key to freeze and admire any frame
- **Retina / HiDPI WebGL Canvas** (`devicePixelRatio` capped at `2x`) with adaptive perspective FOV and point sizing for both desktop and mobile viewports
- **Zero-Dependency Single File** (`index.html`, ~18 KB) with no frameworks, bundlers, or external assets required

---

## 🎮 Controls

| Input | Action |
| :--- | :--- |
| **Move Mouse / Pointer** | Smoothly tilt and orbit the 3D lily bouquet |
| **`Space` Key** | Pause or resume the real-time animation |

---

## 🧠 How It Works

1. **Procedural Geometry Generation (CPU, Startup):**
   - Parametric petal surfaces (`petalSurface`) compute curved, twisted, ruffled 3D meshes with analytical surface normals and directional lighting.
   - Surface points (`PTS`), petal-edge filaments (`HAIR`), and depth-offset horizontal connecting threads (`CONN`) are packed into interleaved `Float32Array` WebGL vertex buffers (`44` bytes per vertex).
2. **Real-Time Animation & Rendering (GPU, 60 FPS):**
   - A custom GLSL vertex shader displaces every vertex in real time using layered 3D sine-wave flow fields and per-particle seeds.
   - The renderer draws the scene in three passes: opaque depth-tested point clouds (`gl.POINTS`), soft alpha-blended connecting threads (`gl.LINES`), and glowing edge filaments (`gl.LINES` with subtle depth bias).

---

## 📂 Project Structure

```text
Flower/
├── index.html          # Complete self-contained HTML, CSS, procedural 3D generator & WebGL/GLSL renderer
├── public/
│   └── banner.jpg      # Project README banner artwork
└── README.md           # Project documentation
```

---

## ⚡ Getting Started

### Clone Repository

```bash
git clone https://github.com/AmitDas4321/Flower.git
cd Flower
```

### Run Locally

Because the entire experience lives in a single zero-dependency `index.html`, you can run it either directly or via any local static server:

- **Direct:** Double-click `index.html` to open it in any modern browser with WebGL enabled.
- **Local Server:**

```bash
npx serve .
```

Or open `index.html` with **VS Code Live Server**.

---

## 🏗️ Tech Stack

- **HTML5 & CSS3** — Full-viewport responsive black canvas host
- **Vanilla JavaScript (ES6+)** — Procedural botanical math, seeded PRNG, and interleaved `Float32Array` buffers
- **Raw WebGL 1.0 & GLSL** — Custom vertex/fragment shaders, GPU flow-field animation, depth testing, and alpha-blended line passes

---

## 🚀 Deployment

The project is 100% static with zero build requirements. Deploy effortlessly on:

- **GitHub Pages**
- **Vercel**
- **Netlify**

Simply connect the repository and publish the root directory—no install or build command needed.

---

## 📬 Support

<p align="center">
  <a href="https://t.me/BlueOrbitDevs">
    <img src="https://img.shields.io/badge/Telegram-Support-blue?style=for-the-badge&logo=telegram">
  </a>
</p>

---

## 📜 License

<img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge">

This project is available under the MIT License.

---

<p align="center">
  <b>Made with ❤️ by <a href="https://amitdas.site">Amit Das</a></b><br>
  🚀 Building modern digital experiences.
</p>

<p align="center">
  ⭐ If you like this project, consider giving it a star!
</p>
