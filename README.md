<div align="center">

<!-- HERO BANNER -->

<img
  src="assets/Prompto.gif"
  alt="Prompto Full-Screen Demo"
  width="100%"
  style="display:block; width:100%; max-width:100%; height:auto; margin:0; padding:0;"
/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:07090c,50:0f172a,100:0284c7&height=210&section=header&text=PROMPTO&fontSize=68&fontColor=f8fafc&fontAlignY=38&desc=Interactive%203D%20Character%20%E2%80%A2%20Wardrobe%20%E2%80%A2%20Auto-Rig%20%E2%80%A2%20Prompt%20Studio&descAlignY=65&descColor=7dd3fc" width="100%" alt="Prompto Studio Banner" />

<p>
  <a href="https://anibarman.github.io/Prompto/">
    <img src="https://img.shields.io/badge/Launch_Live_Studio-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Launch Live Studio" />
  </a>
  <img src="https://img.shields.io/badge/Three.js-0.187.0-000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js 0.187.0" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38BDF8?style=for-the-badge&logo=tailwindcss&logoColor=0f172a" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Zero_Build-Single_HTML-10b981?style=for-the-badge" alt="Zero Build Single HTML" />
</p>

<p>
  <img src="https://img.shields.io/badge/Auto--Rig-24_Bones_%7C_26_Pins-10b981?style=flat-square" alt="24-Bone Auto-Rig" />
  <img src="https://img.shields.io/badge/Pose_Library-224+_Poses-6366f1?style=flat-square" alt="Pose Library" />
  <img src="https://img.shields.io/badge/3D_Loaders-10_Formats_+_Embeds-0ea5e9?style=flat-square" alt="10 3D Formats" />
  <img src="https://img.shields.io/badge/Prompt_Targets-6_AI_Engines-8b5cf6?style=flat-square" alt="6 AI Engines" />
  <img src="https://img.shields.io/badge/Vault-IndexedDB_+_OPFS_+_Cloud-f59e0b?style=flat-square" alt="Vault Storage" />
</p>

<p>
  <a href="#overview">Overview</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#domains">Workspace Domains</a> •
  <a href="#autorig">24-Bone Auto-Rig</a> •
  <a href="#prompt-engine">Prompt Compiler</a> •
  <a href="#formats">Formats &amp; Vault</a> •
  <a href="#quickstart">Quick Start</a> •
  <a href="#shortcuts">Shortcuts</a>
</p>

</div>

---

<a id="overview"></a>
## 🌟 Overview

**Prompto** is a browser-native, zero-build **3D Character, Wardrobe, Rigging, and Prompt Engineering Studio** built on Three.js and WebGL. It bridges real-time 3D spatial staging with deterministic AI prompt compilation—allowing creators, art directors, and technical artists to import 3D characters, auto-rig static meshes, pose across 13 kinematic axes, lock camera optics, and export camera-locked prompts or 30 FPS animated `.GLB` files directly from the browser.

### Core Capabilities at a Glance

| Pillar | Capabilities |
| :--- | :--- |
| **🎥 Real-Time 3D Viewport** | Full 360° spherical orbit (including `-85°` nadir), ACES Filmic tone mapping, PMREM studio lighting, adaptive pixel ratio, and Cinema Clean HUD. |
| **🦴 24-Bone Auto-Rig & QA** | Volumetric 26-landmark scanner, interactive mirror/chain pin editor, seam-aware Laplacian weight smoothing, 4-pose deformation QA, and 30 FPS `.GLB` export. |
| **👗 8-Domain Wardrobe Studio** | 4-tier garment taxonomy, Smart Auto-Tailor, color harmony engine, textile rheology (GSM, opacity, weave relief), and strict age-safety gates. |
| **🧠 Camera-Locked Prompting** | Single-direction canonical prompt pipeline with 7 global inclusion switches, field locks, smart negative prompts, Reference Image Edit Studio, and ComfyUI JSON graphs. |
| **💾 Local-First & Cloud Vault** | Multi-layer persistence via IndexedDB, OPFS mirroring, Permanent Disk Folder sync, Cloud Drive Backup/Revive, and Portable HTML export. |

---

<a id="architecture"></a>
## ⚡ Studio Architecture

Prompto runs as a deterministic, single-direction state and rendering pipeline with zero server dependencies:

```mermaid
flowchart LR
    A["📦 3D Assets & Embeds<br/>FBX · GLB · OBJ · STL · USDZ · Iframe"] --> B["🦴 Humanoid Check & Auto-Rig<br/>26 Landmarks → 24 Canonical Bones"]
    B --> C["🎛️ Canonical State & 4 Domains<br/>Character · Appearance · Env · Rig"]
    C --> D["🎥 Three.js WebGL Viewport<br/>PBR · PMREM · 360° Orbit · 13-Axis IK"]
    C --> E["🧠 Canonical Prompt Compiler<br/>7 Inclusion Switches + Field Locks"]
    E --> F["🚀 Multi-Engine Adapters<br/>Universal · Flux · MJ · SDXL · Imagen · ComfyUI"]
    D --> G["💾 Multi-Layer Vault<br/>IndexedDB · OPFS · Disk · Cloud · GLB"]
```

---

<a id="domains"></a>
## 🎛️ 4 Workspace Domains

Switch seamlessly between domains using keys **`1`–`4`** or the bottom studio dock:

| Key | Domain | Core Modules & Controls |
| :-: | :--- | :--- |
| **`1`** | **Character** | **Body & Anatomy**: Parametric proportions, `cm/kg` & `in/lbs` live conversion, cup/underbust auto-sync, BMI/BSA/WHR telemetry, age-safety gates.<br>**Wardrobe & Tailoring**: 8 macro-domains, 4-tier taxonomy, cross-catalog search, Smart Auto-Tailor, textile GSM/opacity/weave relief, capsule ensembles. |
| **`2`** | **Appearance** | **Face & Hair**: Facial morphology, FACS micro-expressions (eye gaze, mouth & brow nuances), hair volume/shine/texture.<br>**Pose Library**: 224+ poses across 16 categories, weighted A/B pose blender, 4 anatomical layer locks, L/R hand gesture studio, CoG/ROM meter.<br>**Field Locks & Checks**: 20-rule compatibility diagnostics, domain/field lock matrix, and built-in configuration self-check. |
| **`3`** | **Environment** | **Location & Airflow**: 40+ indoor/outdoor sets with 1-click Auto-Harmonize, 36 weather/atmosphere profiles, directional airflow physics (m/s & dynamic pressure Pa).<br>**Camera & Lighting**: Camera bodies, prime/cinema lenses, exposure triangle (`f/`, shutter, ISO, EV), Kelvin WB, key/rim azimuth & elevation, thin-lens DoF & bokeh estimator. |
| **`4`** | **Rig & Prompt** | **Rig & Camera Orbit**: 13-axis quaternion kinematics, keyframe motion timeline, 24-bone Auto-Rig & QA Center, unified root+bone timeline.<br>**Assets & Shot List**: Persistent 3D asset manager, multi-camera Shot List with bound scene snapshots.<br>**Prompt Builder & Ref Edit**: 6 target AI engines, Complete Setting Register, Reference Image Edit Studio with local palette extraction, Project Hub & Checkpoints. |

---

<a id="autorig"></a>
## 🦴 24-Bone / 26-Landmark Auto-Rig Pipeline

Import any static humanoid mesh (`.OBJ`, `.FBX`, `.GLB`, `.STL`, etc.) and convert it into a live, posable, export-ready skeletal character:

```mermaid
graph TD
    M["Static 3D Humanoid Mesh"] --> S["1. Humanoid Check & Cleanup<br/>Validates single figure & prunes props/floors"]
    S --> P["2. Volumetric Landmark Scan<br/>Auto-orients +Z front & places 26 joint pins"]
    P --> E["3. Interactive Pin Refinement<br/>Mirror Symmetry · X-Ray · Chain Follow · Undo/Redo"]
    E --> R["4. 24-Bone Canonical Bind<br/>Seam-aware Laplacian weight smoothing"]
    R --> Q["5. Post-Rig & Deformation QA<br/>Weight normalization + 4-pose heuristic test"]
    Q --> X["6. Live 13-Axis Posing & 30 FPS GLB Export"]
```

<details>
<summary><strong>Inspect Auto-Rig Technical Specifications</strong></summary>

- **Coordinate Convention**: Right-handed `+Y` Up, `+Z` Front, `+X` Left, normalized in metres (`1.75m` canonical height).
- **Pre-Rig Validation**: Checks mesh bounds, X/Y/Z landmark envelopes, bilateral left/right polarity, spinal/cranial ordering, and minimum segment lengths.
- **Post-Rig & Weight Repair**: Detects unnormalized skin weights, orphan vertices, and invalid node transforms with 1-click auto-repair and model-scoped rollback snapshots.
- **Motion Synthesis**: 12 built-in procedural motions (`Idle`, `Walk`, `Run`, `Sit`, `Dance`, `Sleep`, `Bend`, `Jump`, `Wave`, `Crouch`, `Stretch`, `Look Around`) with breathing, gaze look-at, weight sway, and floor IK.

</details>

---

<a id="prompt-engine"></a>
## 🧠 Camera-Locked Prompt Compiler & Reference Edit Studio

Prompto compiles every active 3D parameter through a validated **Canonical Prompt Model** so your generated text matches the exact 3D viewport framing:

- **7 Global Section Inclusion Switches**: Toggle `Identity`, `Anatomy`, `Face & Hair`, `Wardrobe`, `Pose & Rig`, `Environment`, and `Camera & Light` independently across *all* output formats (including SDXL).
- **Prompt Lifecycle Tracking**: Tracks `Ready` → `Previewed` → `Generated` → `Exported` → `Stale` states using deterministic state signatures (`SIG-XXXXXXXX`).
- **Complete Setting Register**: Audits every canonical field with live status (`INCLUDED`, `NONE`, `EXCLUDED_BY_SWITCH`, `SUPPRESSED_BY_DEPENDENCY`, or `UNSUPPORTED_BY_ADAPTER`).
- **Reference Image Edit Studio**: Load a local image or capture the live 3D viewport to extract dominant color swatches, lock up to 6 preservation anchors, and compile targeted edit instructions for **Flux.1 Kontext**, **GPT-Image**, **Midjourney `--cref`**, **SDXL ControlNet**, or **ComfyUI JSON**.

---

<a id="formats"></a>
## 📦 Supported Formats, Engines & Storage Vault

| Category | Supported Formats / Targets |
| :--- | :--- |
| **3D Model Loaders** | `FBX` · `GLB` · `GLTF` · `OBJ (+MTL)` · `STL` · `3MF` · `USDZ` · `PLY` · `DAE` · `3DS` (local files + HTTPS CORS URLs) |
| **Interactive Embeds** | `Sketchfab` · `Spline` · `Marmoset` · Custom `<iframe>` (Fullscreen Interactive / Behind 3D Rig / Floating PiP) |
| **AI Prompt Engines** | `Universal Pro` · `Flux.1 Dev` · `Midjourney v6.1` · `SDXL / Pony` · `Imagen 3` · `ComfyUI API JSON` |
| **3D & Data Exports** | `Animated GLB (30 FPS)` · `Human-Only Cleaned GLB` · `Shot List TXT` · `Look Recipe TXT` · `CSV` · `.prompto.json` |
| **Storage & Cloud Vault** | `IndexedDB` · `OPFS Mirror` · `Permanent Disk Folder Sync` · `Google Drive` · `OneDrive` · `Dropbox` · `Portable HTML` |

---

<a id="quickstart"></a>
## 🚀 Quick Start

Prompto requires **no build step, bundler, or backend server**. Run it directly from GitHub Pages or serve it locally:

```bash
# 1. Launch Live Web App
https://anibarman.github.io/Prompto/

# 2. Clone & Run Locally (recommended for full File System & storage APIs)
git clone https://github.com/anibarman/Prompto.git
cd Prompto
npx serve .
```

> **Note:** First load fetches Three.js (`0.187.0`), Tailwind CSS, and Google Fonts from CDN. All 3D processing, auto-rigging, prompt compilation, and project storage execute 100% locally in your browser.

---

<a id="shortcuts"></a>
## ⌨️ Keyboard Shortcuts & Workflow Suite

| Shortcut | Action | Shortcut | Action |
| :---: | :--- | :---: | :--- |
| **`1` – `4`** | Switch Studio Domain | **`Space`** | Toggle 360° Turntable |
| **`I`** | Open / Focus Inspector Drawer | **`F`** | Toggle Stage Pedestal |
| **`Ctrl/⌘ + K`** | Universal Command Palette | **`H`** | Toggle Cinema Clean HUD |
| **`Ctrl/⌘ + Z / Y`** | Undo / Redo (80-step history) | **`L`** | Lock / Unlock Active Domain |
| **`Arrow Keys / WASD`** | Orbit & Zoom 3D Camera | **`?`** | Open Workspace Guide |

### Advanced Workflow & Audit Hub (`⚙ Advanced & audit`)
- **Granular History**: Inspect step-by-step parameter diffs and selectively revert individual fields.
- **Batch & Bulk Engine**: Bulk lock/unlock domains, sync focal lengths across Shot Lists, and batch-manage presets.
- **Delta & Dry-Run I/O**: Export incremental delta patches and preview schema-mapped JSON imports before committing.
- **IF-THEN Automation Rules**: Trigger automatic studio adjustments (e.g., boost rim light on nadir angles or raise shutter speed under strong wind).

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0284c7,50:0f172a,100:07090c&height=90&section=footer" width="100%" alt="Prompto Footer" />
</div>
