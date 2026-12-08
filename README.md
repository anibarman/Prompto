<div align="center">

<!-- HERO BANNER -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:07090c,40:0f172a,75:0369a1,100:38bdf8&height=230&section=header&text=PROMPTO%202.7&fontSize=72&fontColor=f8fafc&fontAlignY=38&desc=Pro%20Biomechanical%20Pose%2C%20Wardrobe%20%26%20Camera-Locked%203D%20Prompt%20Studio&descAlignY=62&descSize=18&animation=fadeIn" alt="Prompto 2.7 Banner" width="100%" />

<!-- STATUS BADGES -->
<p align="center">
  <img src="https://img.shields.io/badge/Version-2.7.0-38bdf8?style=for-the-badge&logo=sparkles&logoColor=0f172a" alt="Version 2.7.0" />
  <img src="https://img.shields.io/badge/Three.js-0.187.0-000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js 0.187.0" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-CDN-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Architecture-Single--File_HTML5-10b981?style=for-the-badge&logo=html5&logoColor=white" alt="Single-File HTML5" />
  <img src="https://img.shields.io/badge/Poses-224_Biomechanical-818cf8?style=for-the-badge" alt="224 Poses" />
  <img src="https://img.shields.io/badge/Refresh-Up_to_240_FPS-f59e0b?style=for-the-badge" alt="240 FPS" />
</p>

<p align="center">
  <strong>Zero-Build, Local-First 3D Fashion, Biomechanical Rigging &amp; Multi-Engine AI Prompt Architecture.</strong><br/>
  Import rigged 3D characters &amp; environments, articulate 13-axis quaternion kinematics, simulate airflow &amp; studio optics, and compile mathematically camera-locked prompts for Flux, Midjourney, SDXL, Imagen 3 &amp; ComfyUI.
</p>

[🚀 Quick Start](#-quick-start) • [🏛️ Architecture](#️-system-architecture) • [✨ Core Studios](#-four-pillar-studio-workspace) • [📦 3D Asset Vault](#-3d-asset-control-center--permanent-vault) • [⌨️ Hotkeys](#️-keyboard-shortcuts)

</div>

---

## 🌟 Why Prompto 2.7?

Most AI prompt builders rely on disconnected text tags that drift in camera angle, anatomy, and wardrobe consistency. **Prompto 2.7** bridges real-time **Three.js WebGL 3D staging** with a **deterministic, schema-validated prompt compiler** inside a single portable `index.html` file:

- **Camera-Locked Spatial Framing:** Orbit 360°—including extreme **Nadir (`-85°`)** and **Zenith (`+85°`)**—and automatically lock the exact relative azimuth, elevation, focal length (`24–135mm`), and shot scale into your prompt.
- **224-Pose Biomechanical Studio:** Browse 16 anatomical categories with live procedural SVG skeletons, weighted two-pose blending, anatomical layer locks, and real-time Center-of-Gravity (CoG) / cervical-thoracic torsion telemetry.
- **13-Axis World-Space Quaternion Retargeting:** Pose uploaded `.fbx`, `.glb`, `.gltf`, or `.vrm` characters (Mixamo, Rigify, UE5, Daz3D, custom) with automatic T-Pose-to-A-Pose relaxation and 360° front calibration.
- **Zero-Backend Persistence:** Stores projects, checkpoints, and 3D model binaries locally via **IndexedDB**, **OPFS**, optional **Disk Folder Auto-Sync**, and **Self-Contained HTML** exports.

---

## 🏛️ System Architecture

```mermaid
flowchart TB
    subgraph UI["Spatial HUD & Slide-Up Glass Inspector"]
        D1["1. Identity & Wardrobe"]
        D2["2. Face, Hair & Pose Lab"]
        D3["3. World, Airflow & Optics"]
        D4["4. 3D Rig, Assets & Prompts"]
    end

    subgraph CORE["Centralized State & Validation Engine"]
        PATCH["applyPatch() Transaction Bus"]
        GUARD["Age Safety Gates & 20-Rule Diagnostics"]
        INTER["Cross-Domain Interconnectivity Graph"]
        RULES["IF-THEN Automation & Diff Audit Trail"]
    end

    subgraph STAGE["Three.js 0.187.0 PBR WebGL Stage (Up to 240 FPS)"]
        CAM["24mm Full-Frame Spherical Camera (-85° to +85°)"]
        RIG["13-Axis Quaternion Retargeter"]
        ASSETS["3D Asset Control Center (FBX/GLB/OBJ/Embed)"]
        ENV["4-Point Studio Lighting, Fog & Wind Motes"]
    end

    subgraph OUT["Multi-Engine Compilers & Persistence"]
        COMP["Universal / Flux / MJ v6 / SDXL / Imagen 3 / ComfyUI"]
        REF["Reference Image Edit Studio + Palette Vision"]
        HUB["IndexedDB Project Hub + OPFS + Disk Vault"]
    end

    UI --> PATCH
    PATCH --> GUARD --> INTER --> RULES
    INTER --> STAGE
    INTER --> COMP
    INTER --> REF
    PATCH --> HUB
```

---

## ✨ Four-Pillar Studio Workspace

### 1. 🧬 Identity & Wardrobe Architecture
| Module | Capabilities |
| :--- | :--- |
| **Parametric Anatomy & Biometrics** | Live height, shoulder, chest/bust, waist, and hip scaling with automatic anthropometric sync (`cm/kg` or `in/lbs`), bidirectional **Underbust + Cup Size ↔ Bust** sync, BMI, WHR, BSA, and Golden Ratio telemetry. |
| **Global Heritage Taxonomy** | 14 Macro Heritage tracks expanding into structured **Country / Region → Ethno-Linguistic Subgroups** with instant search. |
| **Gender-Wise 120-Piece Capsules** | Dedicated Feminine & Masculine silhouette tracks, curated 1-click capsule outfits, pinned favorites, and global traditional & couture collections. |
| **Couture Material Physics** | PBR weave relief, fabric GSM (`60–550`), opacity, drape fluidity, thermal clo, wind deflection angle, color-harmony trim suggestions, and family-specific tailoring (collars, cuffs, drapes, pleats, closures). |
| **Strict Age Safety Gates** | Fail-closed age guards (`Child`, `Teen`, `None`) automatically sanitize adult-only categories, fabrics, expressions, and poses. |

### 2. ✨ Face, Hair, Pose & Editorial Styling
| Module | Capabilities |
| :--- | :--- |
| **FACS Micro-Acting Lab** | Facial shape, iris color, eye/brow/lip sculpture, makeup, and **Facial Action Coding System (FACS)** presets with expression intensity, eye-contact, mouth, and brow micro-actions. |
| **Pro Biomechanical Pose Studio v2.0** | **224 Poses across 16 Categories** with live SVG skeleton previews, Contact & Subject filters (`Grounded`, `Seated`, `Floor`, `Airborne`, `Inverted`, `Solo`, `Duo/Group`). |
| **Weighted Blender & Layer Locks** | Blend any two poses (`0–100%`), mirror `L ↔ R`, lock independent anatomical layers (*Lower Body*, *Upper Body*, *Hands*, *Head/Face*), and articulate **18 independent L/R hand & wrist gestures**. |
| **20-Rule Diagnostic Auditor** | Real-time coherence scoring across rig torsion, footwear context, indoor/outdoor weather logic, shutter speed vs. wind velocity, and airborne/seated physics with 1-click auto-fix. |

### 3. 🌪️ World Environment, Airflow & Optics
| Module | Capabilities |
| :--- | :--- |
| **40+ World Sets (8 Domains)** | Heritage Palaces, Cyclorama Studios, Urban Nightlife, Luxury Interiors, Coastal/Aquatic, Wilderness/Alpine, Sci-Fi Worlds, and Editorial Suites—with **Auto-Harmonize Set** synchronization. |
| **CFD Airflow & Wind Proxy** | Directional wind vectors (`Off` to `Below`) computing jet outlet velocity, subject-plane speed ($v = Q/A$ with distance decay), dynamic pressure ($q = \frac{1}{2}\rho v^2$), Beaufort scale, and Reynolds number. |
| **Optical DoF & Exposure Engine** | Full-frame camera bodies & prime/cinema lenses, aperture/shutter/ISO exposure triangle, live **HFOV/VFOV**, hyperfocal distance, bokeh circle diameter, Kelvin white balance (`2400K–8500K`), and EV compensation. |

### 4. 🦴 13-Axis 3D Rig & Master Prompt Engine
| Module | Capabilities |
| :--- | :--- |
| **13-Axis Kinematics & Timeline** | Articulated Head (Yaw/Pitch/Roll), Spine (Twist/Lean), Pelvis (Shift), L/R Shoulders (Abduct/Pitch), L/R Elbows, and Knee Flexion—plus an 8-keyframe smooth motion interpolator. |
| **Multi-Engine Prompt Compiler** | Generates **Universal Pro**, **Flux.1 Dev**, **Midjourney v6** (`--ar`, `--no`), **SDXL / Pony**, **Imagen 3**, **ComfyUI API JSON**, **Human Brief**, **3D View-Match Lock**, and **Multi-Camera Contact Sheets**. |
| **Reference Image Edit Studio** | Load a local image or capture the live 3D viewport to extract dominant color swatches, configure 6 preservation anchors, and compile targeted edit prompts for **Flux.1 Kontext**, **GPT-Image**, **Midjourney `--cref`**, and **SDXL ControlNet**. |
| **Keyword NLP Auto-Fill** | Type natural language (e.g., *"28yo Japanese woman in crimson silk kimono, Tokyo neon rain, low angle 85mm"*) to auto-configure all four domains simultaneously. |

---

## 📦 3D Asset Control Center & Permanent Vault

Prompto 2.7 ships with an empty, lightweight stage so you can import your own characters, scenes, and embeds with zero bloat:

- **Supported 3D Formats:** `.fbx`, `.glb`, `.gltf` (+ companion `.bin`/textures), `.obj` (+ `.mtl`), `.stl`, `.3mf`, `.usdz`, `.ply`, `.dae`, `.3ds`
- **Remote & Interactive Embeds:** Load CORS-enabled HTTPS model URLs or paste sanitized **Sketchfab / Spline / `<iframe>`** embed snippets with 3 stage modes: *Interactive Fullscreen*, *Behind 3D Character Rig*, or *Floating PiP*.
- **Multi-Layer Persistence:**
  1. **IndexedDB + OPFS Mirror:** Automatic browser-profile persistence with SHA-256 duplicate detection and storage quota pre-checks.
  2. **Permanent Disk Folder Vault:** Link a local desktop folder (File System Access API) for automatic off-browser mirroring that survives site-data wipes.
  3. **Self-Contained HTML Export:** Package the entire app + all uploaded 3D model binaries into a single portable `.html` file.

---

## ⚙️ Enterprise Workflow & Reliability Suite

Accessible via **`⌘K` Palette** or **⚙ Ops & Audit** in the HUD:

- **Granular Visual History:** Inspect step-by-step parameter diffs across up to 80 snapshots and selectively revert a single field without losing unrelated work.
- **Batch & Bulk Engine:** Mass lock/unlock domains, batch-export camera shot prompts, or bulk-manage saved presets.
- **Delta Exports & Dry-Run Imports:** Export only parameters modified since your last checkpoint, or validate external JSON payloads with two-way schema remapping before committing.
- **IF-THEN Automation Rules:** Trigger automatic adjustments (e.g., *boost Rim Light on Nadir angles*, *raise Shutter Speed under strong wind*).
- **Offline Mutation Queue:** Queues edits during network drops with deterministic local-vs-remote conflict resolution.

---

## 🚀 Quick Start

Prompto 2.7 requires **no Node.js, no bundler, and no installation**.

### Option 1: Open Directly
1. Download or clone this repository.
2. Open `index.html` in any modern WebGL2-capable browser (Chrome, Edge, Safari, Firefox).
3. *(Optional)* Click the **3D Cube icon** (top-right rail) or navigate to **3D Rig → 3D Model Assets** to import a `.glb` / `.fbx` character or environment.

### Option 2: Run via Local Static Server *(Recommended for ES Modules & Disk Vault)*
```bash
# Python 3
python3 -m http.server 8080

# Or Node.js (npx)
npx serve .
```
Then open `http://localhost:8080` in your browser.

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| **`1` – `4`** | Switch between Workspace Domains (*Identity*, *Styling*, *World*, *3D Rig*) |
| **`I`** | Open Studio Inspector Drawer for active domain |
| **`Ctrl/Cmd + K`** | Open Universal Command Palette |
| **`Space`** | Toggle 360° Turntable Showcase |
| **`F`** | Toggle Studio Stage Pedestal & Polar Calibration Grid |
| **`H`** | Toggle Cinema Clean HUD (unobstructed viewport) |
| **`Arrow Keys` / `WASD`** | Orbit 3D camera & zoom (`Q`/`E` for vertical pivot height) |
| **`Ctrl/Cmd + Z` / `Shift + Z`** | Undo / Redo session state |
| **`?`** | Open Studio Architecture & Hotkey Guide |
| **`Esc`** | Dismiss active modal or inspector drawer |

---

## 🛠️ Tech Stack & Runtime API

- **Rendering:** Three.js `0.187.0` (ACES Filmic Tone Mapping, PMREM Studio Environment Maps, PCF Shadows, Physical PBR Materials)
- **Styling:** Tailwind CSS (CDN) + Smoked-Glass Spatial HUD (`Inter` & `JetBrains Mono`)
- **Storage:** IndexedDB, Origin Private File System (OPFS), File System Access API, LocalStorage Recovery Journal
- **Developer Console API:** Prompto exposes a frozen runtime bridge at `window.Prompto` (aliased as `window.ModelCraftPro`) for automation and debugging:

```js
// Inspect canonical state or generate prompts programmatically
const state = window.Prompto.getState();
const prompt = window.Prompto.getMasterPrompt();
const audit = window.Prompto.runDiagnostics();
```

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:38bdf8,50:0f172a,100:07090c&height=100&section=footer" width="100%" alt="Footer Wave" />
</div>