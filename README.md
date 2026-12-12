# Prompto

**Interactive 3D Character, Wardrobe, Rig, and Prompt Studio**

Prompto is a single-file, browser-based 3D character staging, auto-rigging, and camera-locked prompt engineering studio powered by **Three.js (v0.187.0)** and **Tailwind CSS**. Designed for technical artists, 3D look-development workflows, and AI image-generation directors, Prompto unifies 3D viewport kinematics, biomechanical posing, multi-format 3D asset management, and deterministic multi-engine prompt compilation in one zero-build application.

---

## Table of Contents

- [Key Capabilities](#key-capabilities)
- [Workspace Domains](#workspace-domains)
- [Kinetix 24-Bone Auto-Rig & QA Pipeline](#kinetix-24-bone-auto-rig--qa-pipeline)
- [Multi-Format 3D Asset & Cloud Vault System](#multi-format-3d-asset--cloud-vault-system)
- [Prompt Compilation & Target Adapters](#prompt-compilation--target-adapters)
- [Quick Start](#quick-start)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Architecture & Technology Stack](#architecture--technology-stack)
- [Privacy, Security & Storage](#privacy-security--storage)
- [Browser Compatibility](#browser-compatibility)

---

## Key Capabilities

- **Zero-Build Single-File Architecture:** Runs directly in modern desktop and mobile browsers via ES Modules and an import map—no bundler, backend server, or build step required.
- **Camera-Locked 3D Viewport:** Full 360° spherical orbit (including `-85°` nadir worm's-eye elevation), adaptive DPR scaling, VSync / 60 FPS eco-cap toggle, ACES Filmic tone mapping, and live camera telemetry synchronized directly to prompt output.
- **24-Bone / 26-Landmark Auto-Rigging (Kinetix Engine):** Volumetric medial-axis joint detection, interactive 3D X-ray landmark pins, 26-node anatomical SVG reference map, seam-aware Laplacian skin-weight smoothing, and 30 FPS animated `.glb` export.
- **Automated Rig QA & Repair:** Pre-rig and post-rig validation, skin-weight normalization and transform repair, scale-independent 4-pose deformation heuristic testing, and unified Root + Quaternion keyframe timeline.
- **224+ Pose Biomechanical Library:** 16 pose categories with live SVG skeleton previews, two-pose weighted blending, independent anatomical layer locks (Lower, Upper, Hands, Head/Face), 18-preset L/R hand gesture studio, and Center-of-Gravity / ROM telemetry.
- **Deterministic Prompt Pipeline:** Single-direction pipeline (`UI → Canonical State → Validation → Canonical Prompt Model → Engine Adapter`) with 7 global inclusion switches, field-level locks, lifecycle freshness tracking (`Ready` / `Previewed` / `Stale` / `Generated` / `Exported`), and zero-leakage negative prompt generation.
- **Workflow & Audit Suite:** Universal Command Palette (`Ctrl+K`), granular history with selective single-field rollback, batch operations, incremental delta export, dry-run schema-mapped JSON import, and conditional `IF-THEN` automation rules.

---

## Workspace Domains

Prompto is organized into four primary studio domains accessible from the bottom dock or keys `1`–`4`:

| Domain | Shortcut | Modules & Capabilities |
| :--- | :---: | :--- |
| **1. Character** | `1` | **Body & Anatomy:** Metric (`cm/kg`) & Imperial (`in/lbs`) auto-converting measurements, parametric body sliders, Cup/Underbust/Bust auto-sync, macro heritage & ethno-linguistic subgroups, skin tones/undertones, and strict age safety gates.<br>**Wardrobe & Tailoring:** 4-tier hierarchical catalog across 8 macro-domains, cross-catalog instant search, smart auto-tailoring, capsule ensembles, textile rheology (GSM, opacity, drape, wind deflection), construction engineering, footwear, and props. |
| **2. Appearance** | `2` | **Face & Hair:** Facial morphology, FACS-inspired expression & micro-acting studio (eye contact, mouth, brow), hairstyle/texture/parting/volume/shine, and makeup.<br>**Pose Library:** 224+ poses, weighted pose blender, layer locks, L/R hand studio, root transform & auto-ground lock, and custom `.json` pose packs.<br>**Field Locks & Checks:** 20+ combination & physics diagnostic rules with one-click conflict resolution and built-in Blueprint QA test suite. |
| **3. Environment** | `3` | **Location & Airflow:** Curated indoor/outdoor sets across 8 world domains, solar time-of-day, season/climate, atmospheric haze & ground wetness, and stylized CFD airflow physics (flow rate $Q$, outlet area $A$, dynamic pressure $q$).<br>**Camera & Lighting:** Camera bodies, prime/cinema lenses, exposure triangle, Kelvin WB, key/rim/fill lighting modifiers, optical DoF/Bokeh telemetry, and transaction diff preview modal. |
| **4. Rig & Prompt** | `4` | **Project & History:** IndexedDB project hub, named checkpoints, field-level diffs, branching, and recovery journal.<br>**Rig & Camera Orbit:** 13-axis quaternion retargeting (Mixamo, Rigify, VRM, Unreal), Kinetix Auto-Rig & Motion Engine, and Diagnostic & Timeline Center.<br>**Assets:** Multi-format 3D import, remote URLs, sanitized embeds, and Cloud/Disk Vault.<br>**Shot List:** Multi-angle camera bookmarks and unified shot sheet export.<br>**Prompt Builder & Reference Edit:** Multi-engine text-to-image and image-to-image prompt compilers.<br>**Presets & Export:** Curated lookbooks, custom presets, CSV/JSON/ComfyUI exports. |

---

## Kinetix 24-Bone Auto-Rig & QA Pipeline

When importing static (unrigged) humanoid meshes, Prompto's integrated **Kinetix Engine** provides a guided rigging workflow:

1. **Auto-Orientation & Landmark Detection:** Automatically detects `+Z` front-facing orientation and estimates 26 anatomical landmarks (8 axial, 10 upper-limb, 8 lower-limb) using volumetric medial-axis slicing.
2. **Interactive 3D Pin Refinement:** Drag X-ray pins directly in the 3D viewport or select nodes on the 26-landmark SVG reference diagram. Supports axis constraints (`X`/`Y`/`Z`/free), mirror symmetry across the character midline plane, kinematic chain follow, volume-center snapping, and undo/redo.
3. **24-Bone Canonical Skeleton Generation:** Binds a 24-bone hierarchy (`hips` through `head`, clavicles/arms/hands, and legs/feet/toes) with seam-aware Laplacian skin-weight smoothing while preserving morph targets and source animations.
4. **Off-Scene Validation & Transactional Swap:** Runs post-rig structural checks (transform validity, bone offsets, skin-weight normalization) and a 4-pose **Sampled Deformation Heuristic** before swapping the rigged character onto the live stage.
5. **Procedural Motion & Export:** Includes 12 synthesized biomechanical motions (`Idle`, `Walk`, `Run`, `Sit`, `Dance`, `Sleep`, `Bend`, `Jump`, `Wave`, `Crouch`, `Stretch`, `Look Around`), a Human Motion State Machine (`Entry → Loop → Exit`), a unified Root + Quaternion keyframe timeline, and 30 FPS animated `.glb` export.

---

## Multi-Format 3D Asset & Cloud Vault System

Prompto ships with no built-in default mannequin—external character and environment models are imported and persisted locally:

- **Supported 3D Formats:** `.glb`, `.gltf`, `.fbx`, `.obj` (with `.mtl` and companion textures), `.stl`, `.3mf`, `.usdz`, `.ply`, `.dae`, and `.3ds`.
- **Remote URLs & Embeds:** Supports CORS-enabled HTTPS model URLs and sanitized `<iframe>` embeds (Sketchfab, Spline, Marmoset) with **Interactive Fullscreen**, **Behind 3D Rig (Backdrop)**, and **Floating PiP** layer modes.
- **Humanoid Requirement Pipeline:** Character slot uploads undergo automated humanoid silhouette/skeleton verification, single-figure enforcement, non-human part pruning (floors, pedestals, lights, cameras, stray props), and optional human-only `.glb` baking.
- **Persistence & Backup Tiers:**
  - **Browser Storage:** IndexedDB + Origin Private File System (OPFS) mirroring with automatic RAM-only fallback warning if storage is restricted.
  - **Permanent Disk Vault:** Direct local folder auto-sync via the File System Access API (survives browser history wipes).
  - **Cloud Drive Backup & Revive:** Universal JSON vault backup and one-click restore via Synced Desktop Folder, Google Drive, Microsoft OneDrive, or Dropbox (provider-bound ephemeral session OAuth tokens—never persisted to disk).
  - **Portable HTML Bundle:** Export a self-contained `Prompto_Portable.html` embedding uploaded model binaries and asset metadata.

---

## Prompt Compilation & Target Adapters

Prompto compiles prompts deterministically from the canonical studio state:

- **Target Formats:**
  - **Universal Pro** (camera-locked natural language with telemetry headers)
  - **Flux.1 Dev** (editorial photography + supplemental optical parameters)
  - **Midjourney v6** (`--ar`, `--v 6.1`, `--style raw`, `--q`, `--no`)
  - **SDXL / Pony** (weighted tag syntax obeying all 7 inclusion switches)
  - **Imagen 3** (photorealistic natural language + lighting coordinates)
  - **ComfyUI API JSON** (structured payload with camera telemetry, optics model, rig joints, and garment spec)
- **Additional Views:** **Human Brief** (readable creative direction), **Complete Setting Register** (field-by-field inclusion & status audit), and **3D View Match** (camera-locked spatial framing).
- **Reference Image Edit Studio:** Load a local image or capture the live 3D viewport to extract aspect ratio and dominant color swatches, configure a 6-anchor preservation matrix, and compile targeted edit prompts for **Universal**, **Flux.1 Kontext**, **GPT-Image**, **Midjourney `--cref`**, **SDXL ControlNet**, and **ComfyUI JSON**.

---

## Quick Start

Because Prompto uses ES Modules (`<script type="module">`) and modern browser storage APIs, serving it over a local HTTP server is recommended (opening via `file://` may restrict certain browser features).

### Option 1: Python (Built-in)

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080/index.html` in your browser.

### Option 2: Node.js (`npx`)

```bash
npx serve .
```

### Option 3: VS Code Live Server

Right-click `index.html` in VS Code and select **Open with Live Server**.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `1` – `4` | Switch active workspace domain (Character / Appearance / Environment / Rig & Prompt) |
| `I` | Open Inspector Drawer for the active domain |
| `Space` | Toggle 360° Turntable showcase |
| `F` | Toggle studio stage pedestal & polar grid |
| `H` | Toggle Cinema Clean HUD mode |
| `Ctrl+K` / `Cmd+K` | Open Universal Command Palette |
| `Ctrl+Z` / `Ctrl+Shift+Z` (`Ctrl+Y`) | Undo / Redo state history |
| `M` | Minimize / restore Auto-Rig Landmark Editor (when active) |
| `?` | Open Workspace Guide & Shortcuts modal |
| `Esc` | Close active modal or inspector drawer |
| `Arrow Keys` / `WASD` / `Q` `E` | Orbit camera, zoom, and adjust pivot height (when viewport is focused) |

---

## Architecture & Technology Stack

- **Core Rendering:** [Three.js `0.187.0`](https://threejs.org/) (`WebGLRenderer`, `PMREMGenerator`, `GLTFExporter`, and 10 format loaders via jsDelivr ESM CDN).
- **Styling:** [Tailwind CSS](https://tailwindcss.com/) (CDN) + custom CSS design tokens (`--glass-bg`, `--z-*` unified layer scale, responsive desktop right-side inspector & mobile bottom-sheet drawer).
- **Typography:** `Inter` and `JetBrains Mono` via Google Fonts.
- **State & Storage:** Schema-versioned (`v5`) canonical state with automated legacy migration, IndexedDB (`Prompto_v4_2_Projects_DB` and `modelcraft_pro_asset_library_v1`), OPFS mirroring, and LocalStorage recovery journaling.
- **Programmatic API:** Exposes `window.Prompto` (and `window.KinetixEngine`, `window.MCAssetManager`, `window.PromptoBlueprintCore`) for console inspection, automated QA (`window.Prompto.runBlueprintQA()`), and scripting.

---

## Privacy, Security & Storage

- **Client-Side Execution:** All 3D parsing, auto-rigging, prompt compilation, and image palette analysis run locally in the browser.
- **Strict Content Security Policy (CSP):** Restricts script, style, font, and frame origins; sanitizes all pasted `<iframe>` embed snippets with strict `sandbox` attributes and HTTPS-only URL enforcement.
- **Ephemeral Cloud Credentials:** Optional OAuth tokens for Google Drive, OneDrive, or Dropbox are held strictly in memory, bound to the selected provider, scrubbed on provider switch/disconnect, and redacted from exported diagnostic reports.
- **External Network Dependencies:** First load requires internet access to fetch Three.js, Tailwind CSS, and Google Fonts from their respective CDNs (unless cached by the browser).

---

## Browser Compatibility

- **Recommended:** Latest **Chrome**, **Edge**, or **Brave** (full support for WebGL2, IndexedDB, OPFS, and File System Access API for Permanent Disk Vault).
- **Supported:** Latest **Safari** and **Firefox** (WebGL2, IndexedDB, and JSON/Portable HTML backup/restore; direct folder linking falls back to manual JSON/HTML vault export).