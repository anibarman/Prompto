<div align="center">

<!-- HERO BANNER -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:07090c,50:0f172a,100:0284c7&height=210&section=header&text=PROMPTO&fontSize=64&fontColor=f8fafc&fontAlignY=38&desc=Interactive%203D%20Character%2C%20Wardrobe%2C%20Rig%20%26%20Prompt%20Studio&descAlignY=62&descColor=7dd3fc" width="100%" alt="Prompto Banner" />

<p>
  <img src="https://img.shields.io/badge/Three.js-0.187.0-000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38BDF8?style=for-the-badge&logo=tailwindcss&logoColor=0f172a" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Auto--Rig-24_Bones_/_26_Pins-10b981?style=for-the-badge" alt="24-Bone Auto-Rig" />
  <img src="https://img.shields.io/badge/Pose_Library-224+_Poses-6366f1?style=for-the-badge" alt="Pose Library" />
  <img src="https://img.shields.io/badge/Storage-IndexedDB_+_Cloud_Vault-f59e0b?style=for-the-badge" alt="Storage" />
</p>

<p>
  <a href="#-studio-preview">Preview</a> •
  <a href="#-architecture-flow">Architecture</a> •
  <a href="#-4-workspace-domains">Domains</a> •
  <a href="#-24-bone-auto-rig-pipeline">Auto-Rig</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-shortcuts">Shortcuts</a>
</p>

</div>

---

## 🖼️ Studio Preview

> Replace the placeholder links below with your own screenshots or `.gif` captures from the live viewport.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://placehold.co/800x450/0b0f19/38bdf8?text=3D+Viewport+%26+Character+Studio" alt="3D Viewport" width="100%" /><br/>
      <sub><b>Interactive 3D Stage</b> — 360° orbit, nadir (-85°) access &amp; turntable</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://placehold.co/800x450/0b0f19/34d399?text=24-Bone+%2F+26-Landmark+Auto-Rig" alt="Auto-Rig" width="100%" /><br/>
      <sub><b>Kinetix Auto-Rig</b> — 26 draggable joint pins &amp; deformation QA</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://placehold.co/800x450/0b0f19/a78bfa?text=224-Pose+Library+%26+Weighted+Blender" alt="Pose Library" width="100%" /><br/>
      <sub><b>Pose Library</b> — SVG previews, L/R mirroring &amp; anatomical layer locks</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://placehold.co/800x450/0b0f19/fbbf24?text=Camera-Locked+Prompt+Builder" alt="Prompt Builder" width="100%" /><br/>
      <sub><b>Prompt Builder</b> — Flux, Midjourney, SDXL, Imagen 3 &amp; ComfyUI JSON</sub>
    </td>
  </tr>
</table>

---

## ⚡ Architecture Flow

```mermaid
flowchart LR
    A[📦 3D Assets<br/>FBX · GLB · OBJ · Embeds] --> B[🦴 Auto-Rig & QA<br/>26 Pins → 24 Bones]
    B --> C[🎛️ 4 Studio Domains<br/>Character · Appearance · Env · Rig]
    C --> D[🎥 3D Viewport<br/>WebGL · Lighting · Orbit]
    C --> E[🧠 Prompt Compiler<br/>Camera-Locked + Inclusion Locks]
    E --> F[🚀 Multi-Engine Export<br/>Universal · Flux · MJ · SDXL · ComfyUI]
    D --> G[💾 Local & Cloud Vault<br/>IndexedDB · OPFS · Drive · GLB]
```

---

## 🎛️ 4 Workspace Domains

| Key | Domain | Core Modules |
| :-: | :--- | :--- |
| **`1`** | **Character** | Parametric body proportions (`cm/kg` & `in/lbs`), age safety gates, 8-domain wardrobe & tailoring studio |
| **`2`** | **Appearance** | Facial morphology, FACS micro-expressions, hair physics, **224-Pose Library**, field locks & rule checks |
| **`3`** | **Environment** | World sets, weather & haze, directional airflow physics, camera body/lens/exposure optics & lighting |
| **`4`** | **Rig & Prompt** | 13-axis kinematics, **24-Bone Auto-Rig**, 3D Assets, Shot List, Prompt Builder, Reference Edit & History |

---

## 🦴 24-Bone Auto-Rig Pipeline

```mermaid
graph TD
    M[Static 3D Humanoid Mesh] --> S[1. Humanoid Check & Cleanup<br/>Prunes non-human props & floors]
    S --> P[2. Volumetric Landmark Scan<br/>Places 26 anatomical pins]
    P --> E[3. Interactive Pin Refinement<br/>Mirror Symmetry · X-Ray · Chain Follow]
    E --> R[4. 24-Bone Canonical Bind<br/>Seam-aware Laplacian weight smoothing]
    R --> Q[5. Deformation & Weight QA<br/>4-pose heuristic test & auto-repair]
    Q --> X[6. Live Posing & 30 FPS GLB Export]
```

---

## 📦 Supported Formats & Engines

<div align="center">

| Category | Supported Formats / Targets |
| :--- | :--- |
| **3D Models** | `FBX` · `GLB` · `GLTF` · `OBJ (+MTL)` · `STL` · `3MF` · `USDZ` · `PLY` · `DAE` · `3DS` |
| **Web Embeds** | `Sketchfab` · `Spline` · `Marmoset` · Custom `<iframe>` (Fullscreen / Backdrop / PiP) |
| **Prompt Targets** | `Universal Pro` · `Flux.1 Dev` · `Midjourney v6.1` · `SDXL / Pony` · `Imagen 3` · `ComfyUI JSON` |
| **Backup & Vault** | `IndexedDB` · `OPFS` · `Local Disk Sync` · `Google Drive` · `OneDrive` · `Dropbox` · `Portable HTML` |

</div>

---

## 🚀 Quick Start

Zero build step required. Everything runs directly in the browser from a single file:

```bash
# Option 1: Open directly in any modern WebGL browser
open index.html

# Option 2: Serve locally (recommended for full module/storage features)
npx serve .
```

---

## ⌨️ Shortcuts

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