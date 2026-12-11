<div align="center">

<!-- HERO BANNER (Replace with your live studio screenshot) -->
<img src="https://placehold.co/1200x420/07090c/38bdf8?text=PROMPTO+4.2.1+%E2%80%94+Kinetix+3D+Pose+%26+Wardrobe+Studio&font=montserrat" alt="Prompto 4.2.1 Hero Banner" width="100%" />

<br />

# PROMPTO `4.2.1`
**Biomechanical 3D Pose, Kinetix Auto-Rig & Multi-Engine Prompt Studio**

<p>
  <img src="https://img.shields.io/badge/Three.js-0.187.0-000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-CDN-38bdf8?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Kinetix_Rig-24_Bones_%2F_26_Pins-34d399?style=for-the-badge" alt="Kinetix Auto-Rig" />
  <img src="https://img.shields.io/badge/Pose_Library-224_Poses-818cf8?style=for-the-badge" alt="224 Poses" />
  <img src="https://img.shields.io/badge/Runtime-Single_HTML_File-f59e0b?style=for-the-badge&logo=html5&logoColor=white" alt="Single File" />
</p>

</div>

---

## 📸 Visual Tour

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://placehold.co/600x340/0f172a/7dd3fc?text=3D+Viewport+%26+Smoked-Glass+HUD" alt="3D Viewport" width="100%" />
      <br /><sub><b>360° / Nadir (-85°) Viewport & Telemetry HUD</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="https://placehold.co/600x340/0f172a/34d399?text=Kinetix+24-Bone+%2F+26-Pin+Auto-Rig" alt="Kinetix Auto-Rig" width="100%" />
      <br /><sub><b>Volumetric 26-Landmark Auto-Rig & Skinning</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://placehold.co/600x340/0f172a/f472b6?text=224-Pose+Encyclopaedia+%26+Blender" alt="Pose Studio" width="100%" />
      <br /><sub><b>224-Pose Encyclopaedia, Layer Locks & L/R Hands</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="https://placehold.co/600x340/0f172a/fbbf24?text=Camera-Locked+Multi-Engine+Prompt+Compiler" alt="Prompt Compiler" width="100%" />
      <br /><sub><b>Flux.1 · Midjourney v6 · SDXL · Imagen 3 · ComfyUI</b></sub>
    </td>
  </tr>
</table>

---

## 🧩 Core Architecture

```mermaid
flowchart LR
    A[📦 3D Assets\nFBX · GLB · OBJ · Embeds] --> B[🦴 Kinetix Auto-Rig\n26 Pins → 24-Bone Rig]
    B --> C[🧍 Pose & Kinematics\n224 Poses · 13-Axis · Timeline]
    D[👗 Identity & Wardrobe\nAnatomy · Fabrics · Airflow] --> C
    C --> E[🎥 3D Camera & Optics\n360° Orbit · Nadir · Kelvin]
    E --> F[🧠 Prompt Compiler\nMaster · RefEdit · Shot Sheet]
```

---

## ⚡ Feature Matrix

| Module | Highlights |
| :--- | :--- |
| 🦴 **Kinetix Auto-Rig** | 26-landmark volumetric scanner · 24-bone canonical skeleton · Laplacian skin smoothing · 30 FPS GLB export |
| 🧍 **Pose Studio** | 224 poses (16 categories) · Weighted A/B blender · 13-axis kinematics · Independent L/R hand gestures |
| 👗 **Wardrobe & Anatomy** | Parametric body sliders · Global heritage & couture catalog · PBR weave & GSM physics · CFD wind proxy |
| 📦 **3D Asset Vault** | `FBX` `GLB` `GLTF` `OBJ` `STL` `3MF` `USDZ` `PLY` `DAE` `3DS` · Sketchfab/Spline embeds · IndexedDB + OPFS + Cloud |
| 🧠 **Prompt Engine** | Camera-locked spatial framing · Universal / Flux / MJ v6 / SDXL / Imagen 3 / ComfyUI JSON · Reference Edit Studio |
| 🛡️ **Hardened Runtime** | Strict CSP · SHA-256 atomic backup restore · WebGL context recovery · 20-rule diagnostic conflict resolver |

---

## 🚀 Quick Start

```bash
# Zero build step — open directly in any modern WebGL browser
open Prompto_4.2.1_Audited_Fixed.html
```

---

## ⌨️ Hotkeys

<div align="center">

| Key | Action | Key | Action |
| :---: | :--- | :---: | :--- |
| `1` – `4` | Switch Studio Domains | `Space` | Toggle 360° Turntable |
| `I` | Open Inspector Drawer | `F` | Toggle Stage Pedestal |
| `Ctrl+K` | Command Palette | `H` | Cinema Clean HUD |
| `Ctrl+Z` / `Y` | Undo / Redo | `?` | Workspace Guide |

</div>