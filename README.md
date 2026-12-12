<div align="center">

<!-- HERO BANNER (XML-safe, no unescaped ampersands) -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:07090c,50:0f172a,100:0284c7&height=200&section=header&text=PROMPTO&fontSize=64&fontColor=f8fafc&fontAlignY=38&desc=Interactive%203D%20Character%20%E2%80%A2%20Wardrobe%20%E2%80%A2%20Rig%20%E2%80%A2%20Prompt%20Studio&descAlignY=64&descColor=7dd3fc" width="100%" alt="Prompto Banner" />

<p>
  <a href="https://anibarman.github.io/Prompto/">
    <img src="https://img.shields.io/badge/Launch_Live_Studio-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Launch Live Studio" />
  </a>
  <img src="https://img.shields.io/badge/Three.js-0.187.0-000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38BDF8?style=for-the-badge&logo=tailwindcss&logoColor=0f172a" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Auto--Rig-24_Bones_%7C_26_Pins-10b981?style=for-the-badge" alt="24-Bone Auto-Rig" />
  <img src="https://img.shields.io/badge/Pose_Library-224+_Poses-6366f1?style=for-the-badge" alt="Pose Library" />
  <img src="https://img.shields.io/badge/Storage-IndexedDB_+_Cloud_Vault-f59e0b?style=for-the-badge" alt="Storage" />
</p>

<p>
  <a href="#architecture">Architecture</a> •
  <a href="#domains">Workspace Domains</a> •
  <a href="#autorig">24-Bone Auto-Rig</a> •
  <a href="#formats">Formats &amp; Engines</a> •
  <a href="#quickstart">Quick Start</a> •
  <a href="#shortcuts">Shortcuts</a>
</p>

</div>

---

<a id="architecture"></a>
## ⚡ Studio Architecture

```mermaid
flowchart LR
    A["📦 3D Assets<br/>FBX · GLB · OBJ · Embeds"] --> B["🦴 Auto-Rig & QA<br/>26 Pins → 24 Bones"]
    B --> C["🎛️ 4 Studio Domains<br/>Character · Appearance · Env · Rig"]
    C --> D["🎥 3D Viewport<br/>WebGL · Lighting · 360° Orbit"]
    C --> E["🧠 Prompt Compiler<br/>Camera-Locked + Inclusion Locks"]
    E --> F["🚀 Multi-Engine Export<br/>Universal · Flux · MJ · SDXL · ComfyUI"]
    D --> G["💾 Local & Cloud Vault<br/>IndexedDB · OPFS · Drive · GLB"]
```

---

<a id="domains"></a>
## 🎛️ 4 Workspace Domains

| Key | Domain | Core Visual & Interactive Modules |
| :-: | :--- | :--- |
| **`1`** | **Character** | Parametric body proportions (`cm/kg` & `in/lbs`), age safety gates, 8-domain wardrobe & tailoring studio |
| **`2`** | **Appearance** | Facial morphology, FACS micro-expressions, hair physics, **224-Pose Library**, field locks & rule checks |
| **`3`** | **Environment** | World sets, weather & haze, directional airflow physics, camera body/lens/exposure optics & lighting |
| **`4`** | **Rig & Prompt** | 13-axis kinematics, **24-Bone Auto-Rig**, 3D Assets, Shot List, Prompt Builder, Reference Edit & History |

---

<a id="autorig"></a>
## 🦴 24-Bone / 26-Landmark Auto-Rig Pipeline

```mermaid
graph TD
    M["Static 3D Humanoid Mesh"] --> S["1. Humanoid Check & Cleanup<br/>Prunes non-human props & floors"]
    S --> P["2. Volumetric Landmark Scan<br/>Places 26 anatomical joint pins"]
    P --> E["3. Interactive Pin Refinement<br/>Mirror Symmetry · X-Ray · Chain Follow"]
    E --> R["4. 24-Bone Canonical Bind<br/>Seam-aware Laplacian weight smoothing"]
    R --> Q["5. Deformation & Weight QA<br/>4-pose heuristic test & auto-repair"]
    Q --> X["6. Live Posing & 30 FPS GLB Export"]
```

---

<a id="formats"></a>
## 📦 Supported Formats & Target Engines

<div align="center">

| Category | Supported Formats / Targets |
| :--- | :--- |
| **3D Models** | `FBX` · `GLB` · `GLTF` · `OBJ (+MTL)` · `STL` · `3MF` · `USDZ` · `PLY` · `DAE` · `3DS` |
| **Web Embeds** | `Sketchfab` · `Spline` · `Marmoset` · Custom `<iframe>` (Fullscreen / Backdrop / PiP) |
| **Prompt Targets** | `Universal Pro` · `Flux.1 Dev` · `Midjourney v6.1` · `SDXL / Pony` · `Imagen 3` · `ComfyUI JSON` |
| **Backup & Vault** | `IndexedDB` · `OPFS` · `Local Disk Sync` · `Google Drive` · `OneDrive` · `Dropbox` · `Portable HTML` |

</div>

---

<a id="quickstart"></a>
## 🚀 Quick Start

Zero build step required — run directly from the live deployment or open locally:

```bash
# Live Web App
https://anibarman.github.io/Prompto/

# Local Run (recommended for full module & storage features)
npx serve .
```

---

<a id="shortcuts"></a>
## ⌨️ Keyboard Shortcuts

| Shortcut | Action | Shortcut | Action |
| :---: | :--- | :---: | :--- |
| **`1` – `4`** | Switch Studio Domain | **`Space`** | Toggle 360° Turntable |
| **`I`** | Open / Focus Inspector | **`F`** | Toggle Stage Pedestal |
| **`Ctrl/⌘ + K`** | Command Palette | **`H`** | Cinema Clean HUD |
| **`Ctrl/⌘ + Z / Y`** | Undo / Redo | **`?`** | Workspace Guide |

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0284c7,50:0f172a,100:07090c&height=90&section=footer" width="100%" alt="Footer" />
</div>