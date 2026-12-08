<div align="center">

<!-- HERO BANNER (Replace URL with your actual studio screenshot or banner) -->
<img src="https://placehold.co/1200x420/07090c/38bdf8?text=PROMPTO+3.0+%E2%80%94+Kinetix+v3+Biomechanical+Rig+%26+Wardrobe+Studio&font=montserrat" alt="Prompto 3.0 Hero Banner" width="100%" />

# ◈ PROMPTO 3.0
### **Kinetix v3 Biomechanical Rig & Wardrobe Studio + Camera-Locked Prompt Architecture**

[![Version](https://img.shields.io/badge/Version-3.0.0_(Engine_v2.7)-38bdf8?style=for-the-badge&logo=semanticrelease&logoColor=0f172a)](#)
[![Three.js](https://img.shields.io/badge/Three.js-r187.0_WebGL-000000?style=for-the-badge&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-Glassmorphism_HUD-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Architecture](https://img.shields.io/badge/Build-Zero--Dependency_Single_HTML-10b981?style=for-the-badge&logo=html5&logoColor=white)](#)
[![Storage](https://img.shields.io/badge/Storage-IndexedDB_%2B_OPFS_%2B_Cloud_Vault-818cf8?style=for-the-badge&logo=databricks&logoColor=white)](#)

<p align="center">
  <a href="#-visual-studio-tour">Visual Tour</a> •
  <a href="#-core-pillars">Core Pillars</a> •
  <a href="#-system-architecture">Architecture</a> •
  <a href="#-supported-3d--ai-ecosystems">3D & AI Engines</a> •
  <a href="#-quick-start--keyboard-shortcuts">Shortcuts</a>
</p>

</div>

---

## 🖼️ Visual Studio Tour

> **Note for Repository Maintainers:** Drop your captured viewport PNGs into a `./docs/images/` folder using the filenames below, or keep the high-contrast interactive placeholders ready for GitHub rendering.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://placehold.co/600x340/101319/7dd3fc?text=1.+360%C2%B0+WebGL+Viewport+%26+Smoked-Glass+HUD" alt="360 WebGL Viewport and HUD" width="100%" />
      <br />
      <b>1. Smoked-Glass Spatial HUD & 360° Orbit Stage</b>
      <br />
      <sub>Full nadir (-85°) to zenith (+85°) camera orbit, live VSync FPS telemetry (up to 240Hz), and Cinema Clean Mode (<code>H</code>).</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://placehold.co/600x340/101319/34d399?text=2.+Kinetix+v3+19-Bone+Auto-Rig+%26+Heatmap" alt="Kinetix v3 Auto-Rig and Skin Weights" width="100%" />
      <br />
      <b>2. Kinetix v3 Auto-Rig & Laplacian Skinning</b>
      <br />
      <sub>Drag 3D anatomical joint spheres directly in the viewport to generate a 19-bone humanoid skeleton with vertex weight heatmaps.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://placehold.co/600x340/101319/fbbf24?text=3.+224-Pose+Encyclopaedia+%26+Weighted+Blender" alt="224-Pose Encyclopaedia" width="100%" />
      <br />
      <b>3. 224-Pose Encyclopaedia & Layer Mixer</b>
      <br />
      <sub>Live SVG skeleton previews, two-pose weighted blending, independent L/R hand mudras, and Center-of-Gravity torsion meters.</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://placehold.co/600x340/101319/c084fc?text=4.+Camera-Locked+Multi-Engine+Prompt+Compiler" alt="Camera-Locked Prompt Compiler" width="100%" />
      <br />
      <b>4. Camera-Locked Multi-Engine Prompt Compiler</b>
      <br />
      <sub>Compiles 3D spherical coordinates, 13-axis rig angles, and garment specs into Flux.1, Midjourney v6, SDXL, Imagen 3 & ComfyUI JSON.</sub>
    </td>
  </tr>
</table>

---

## ✨ Core Pillars

### 1. 🧬 Identity, Parametric Anatomy & 120-Piece Wardrobe Capsules
* **Parametric Anthropometrics:** Real-time sliders for Height (`85%–115%`), Shoulders, Chest/Bust (auto-linked with Band & Cup sizing), Waist Taper, and Hip Curve with automatic `cm/kg` ↔ `in/lbs` conversion.
* **Global Heritage & Ethno-Linguistic Tree:** 14 macro-heritage groups branching into 200+ regional and ethno-linguistic subgroups.
* **Gender-Wise Capsule Tracks & Tailoring:** 45+ wardrobe domains covering South Asian, East Asian, MENA, Sub-Saharan African, European Folk, Americas Heritage, and Haute Couture—complete with GSM weight, fabric opacity, weave bump relief, seam finishes, and age-gating safety guards.
* **✦ NLP Keyword Auto-Fill:** Type natural descriptions (e.g., *"28yo Japanese woman in crimson silk kimono, Tokyo neon rain, low angle 85mm"*) to automatically configure all studio domains.

### 2. 🦴 Kinetix v3 Biomechanical Engine & 224-Pose Encyclopaedia
* **13-Axis Quaternion Retargeting:** Calibrates Mixamo, Blender Rigify, VRM/Unity, 3ds Max Biped, and Ready Player Me skeletons with T-Pose → A-Pose relaxation and Z-axis orientation locks.
* **Interactive 3D Auto-Rigging:** Import static meshes (`.obj`, `.stl`, `.glb`, `.fbx`) and drag glowing 3D joint pins (`Chin`, `Shoulders`, `Elbows`, `Wrists`, `Groin`, `Knees`, `Ankles`) with mirror symmetry to synthesize a 19-bone rig with Laplacian-smoothed skin weights.
* **12 Synthesized Motions + 30 FPS GLB Export:** Real-time procedural motion synthesis (*Idle, Walk, Run, Sit, Dance, Sleep, Bend, Jump, Wave, Crouch, Stretch, Look Around*) with crossfade blending, floor IK grounding, and `.glb` animation baking.
* **224-Pose Encyclopaedia:** Searchable across 16 categories with live SVG thumbnails, A↔B weighted pose blending, independent anatomical layer locks, and an 8-keyframe motion interpolator.

### 3. 🌍 World Environment, CFD Airflow & Cinema Optics
* **40+ Atmospheric Sets:** Palatial architecture, cyclorama stages, rainy neon alleys, luxury villas, coastal decks, and sci-fi bio-domes with one-click **Auto-Harmonize Set** lighting/weather synchronization.
* **Stylized Airflow & Wind Physics:** Computes outlet velocity, subject-plane wind speed ($v_{\text{subject}}$), dynamic pressure ($q$ in Pa at $\rho = 1.225\text{ kg/m}^3$), and Beaufort scale estimates.
* **Virtual Cinema Camera:** 24mm–135mm focal lengths, Dutch roll, exposure triangle (`Aperture`, `Shutter`, `ISO`), Kelvin white balance (`2400K–8500K`), and Multi-Camera Contact Sheet bookmarking.

### 4. 📦 Unified 3D Asset Control Center & Triple-Layer Persistence
* **Multi-Format Importer:** Load local files or CORS-enabled URLs for **`.fbx`, `.glb`, `.gltf`, `.obj` (+`.mtl`), `.stl`, `.3mf`, `.usdz`, `.ply`, `.dae`, and `.3ds`**.
* **Interactive Embed Stage:** Sanitized `<iframe>` stage supporting Sketchfab, Spline, and Marmoset viewers in **Interactive Fullscreen**, **Behind 3D Rig Backdrop**, or **Floating PiP** modes.
* **Zero-Loss Storage Vault:** Combines **IndexedDB**, **Origin Private File System (OPFS)** mirroring, **Local Disk Folder Auto-Sync**, **Cloud Drive Sync** (Google Drive, OneDrive, Dropbox), and **Self-Contained Portable HTML Export** (`prompto_4.html`).

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    subgraph UI["Smoked-Glass Spatial HUD"]
        A[1. Identity & Wardrobe]
        B[2. Styling & 224-Pose Lab]
        C[3. World, CFD Wind & Optics]
        D[4. 13-Axis Rig & Prompt Engine]
    end

    subgraph CORE["Reactive State & Guard Engine"]
        S[(Sanitized State Store)]
        G[Age & Safety Guards + 20-Rule Diagnostic Audit]
        H[Undo/Redo Stack + IF-THEN Rules + Offline Queue]
    end

    subgraph RENDER["Three.js r187 WebGL & Kinetix v3"]
        V[360° Camera & PMREM Studio Lighting]
        K[Kinetix 19-Bone Auto-Rig & Quaternion Solver]
        M[Multi-Format Loader & Embed Stage]
    end

    subgraph COMPILER["Camera-Locked Prompt Compiler"]
        P1[Universal / Flux.1 / Imagen 3]
        P2[Midjourney v6 --cref]
        P3[SDXL ControlNet & ComfyUI JSON]
    end

    UI <--> S
    S <--> G
    S <--> H
    S --> V
    S --> K
    M --> K
    S --> COMPILER
```

---

## 🔌 Supported 3D & AI Ecosystems

<div align="center">

| Category | Supported Formats & Targets |
| :--- | :--- |
| **3D Mesh & Rig Formats** | `GLB` • `GLTF` • `FBX` • `OBJ + MTL` • `USDZ` • `STL` • `3MF` • `PLY` • `DAE (Collada)` • `3DS` |
| **Skeleton Standards** | `Mixamo` • `VRM / Unity` • `Blender Rigify` • `3ds Max Biped` • `Ready Player Me` • `Kinetix 19-Bone` |
| **Interactive Web Embeds** | `Sketchfab` • `Spline` • `Marmoset Viewer` • Any HTTPS `<iframe>` Embed Snippet |
| **AI Image Generators** | `Universal Pro` • `Flux.1 Dev / Kontext` • `Midjourney v6.1 (--ar / --cref)` • `SDXL / Pony` • `Imagen 3` • `ComfyUI JSON` |
| **Export & Backup Payloads** | `Self-Contained HTML` • `Universal Vault (.json)` • `30 FPS Animated GLB` • `Multi-Camera Shot Sheet (.txt)` • `Spec (.csv)` |

</div>

---

## 🚀 Quick Start & Keyboard Shortcuts

### Running Locally
Because `index.html` uses ES Module Import Maps (`three@0.187.0`) and WebGL/IndexedDB APIs, serve it over a local HTTP server rather than `file://`:

```bash
# Option 1: Using Python 3
python3 -m http.server 8080

# Option 2: Using Node.js (npx)
npx serve .
```
Then open **`http://localhost:8080`** in any modern desktop or mobile browser (Chrome, Edge, Safari, Firefox).

### Studio Hotkeys

| Shortcut | Action | Shortcut | Action |
| :--- | :--- | :--- | :--- |
| **`1` – `4`** | Switch Workspace Domains | **`Space`** | Toggle 360° Turntable Showcase |
| **`I`** | Open / Focus Studio Inspector Drawer | **`F`** | Toggle Studio Stage Pedestal & Polar Grid |
| **`Ctrl/Cmd + K`** | Open Universal Command Palette | **`H`** | Toggle Unobstructed Cinema Clean HUD |
| **`Ctrl/Cmd + Z`** | Undo Last Parameter Change | **`W A S D` / `Arrows`** | Orbit Camera & Dolly Zoom |
| **`Ctrl/Cmd + Shift + Z`** | Redo Parameter Change | **`?`** | Open Workspace Architecture & Hotkey Guide |

---

## 🛠️ Workflow & Audit Suite (`⚙ Ops & Audit`)

* **Granular History & Selective Rollback:** Inspect step-by-step state diffs and revert a single parameter without losing subsequent edits.
* **Batch & Bulk Operations:** Bulk-lock domains, batch-export selected camera shots, or sync focal lengths across your entire shot sheet.
* **Two-Way Schema Mapping & Dry-Run I/O:** Validate external JSON payloads, remap legacy keys, and preview field-level diffs before committing.
* **IF-THEN Automation Rules:** Trigger automatic adjustments (e.g., *Auto-boost rim light on nadir angles `<= -40°`* or *Enforce `1/500s` shutter when wind flow `>= 12 m³/s`*).

---

<div align="center">
  <sub>Built with Three.js r187, Tailwind CSS, and WebGL PBR Materials · <b>Prompto 3.0 Studio</b></sub>
</div>