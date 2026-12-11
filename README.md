<div align="center">

<img src="https://img.shields.io/badge/PROMPTO-3D%20CHARACTER%20%26%20PROMPT%20STUDIO-0f172a?style=for-the-badge&logo=threedotjs&logoColor=38bdf8" alt="Prompto" height="44" />

<h3>Interactive 3D Character, Wardrobe, Auto-Rig &amp; Camera-Locked Prompt Studio</h3>

<p>
  <img src="https://img.shields.io/badge/Runtime-Single%20HTML%20File-38bdf8?style=flat-square&logo=html5&logoColor=white" alt="Single HTML" />
  <img src="https://img.shields.io/badge/Engine-Three.js%20r187-0f172a?style=flat-square&logo=threedotjs&logoColor=38bdf8" alt="Three.js" />
  <img src="https://img.shields.io/badge/Auto--Rig-24%20Bones%20%2F%2026%20Landmarks-10b981?style=flat-square" alt="24-Bone Auto-Rig" />
  <img src="https://img.shields.io/badge/Pose%20Library-125%2B%20Biomechanical%20Poses-818cf8?style=flat-square" alt="Pose Library" />
  <img src="https://img.shields.io/badge/Storage-IndexedDB%20%2B%20OPFS%20%2B%20Cloud%20Vault-f59e0b?style=flat-square" alt="Storage" />
</p>

<p>
  <a href="#-studio-pipeline">Pipeline</a> •
  <a href="#-core-capabilities">Capabilities</a> •
  <a href="#-24-bone-auto-rig">Auto-Rig</a> •
  <a href="#-formats--exports">Formats</a> •
  <a href="#-quick-start">Quick Start</a>
</p>

</div>

---

## 🔄 Studio Pipeline

```mermaid
flowchart LR
    A[📦 3D Asset Import<br/>GLB · FBX · OBJ · URL · Embed] --> B[🛡️ Humanoid Gate<br/>Single-Figure & Cleanup]
    B --> C[🦴 26-Pin Auto-Rig<br/>24-Bone Canonical Skeleton]
    C --> D[🧍 Pose & Wardrobe<br/>13-Axis Rig · Blender · Drape]
    D --> E[📷 Optics & Stage<br/>360° Orbit · Nadir -85° · Wind]
    E --> F[✨ Camera-Locked Output<br/>Prompts · Shot List · 30FPS GLB]

    style A fill:#0f172a,stroke:#38bdf8,color:#f8fafc
    style B fill:#0f172a,stroke:#34d399,color:#f8fafc
    style C fill:#0f172a,stroke:#818cf8,color:#f8fafc
    style D fill:#0f172a,stroke:#fbbf24,color:#f8fafc
    style E fill:#0f172a,stroke:#f472b6,color:#f8fafc
    style F fill:#0284c7,stroke:#bae6fd,color:#ffffff
```

---

## ✨ Core Capabilities

| Domain | Visual Module | Key Highlights |
| :---: | :--- | :--- |
| **1** | **Character & Wardrobe** | Parametric body ratios, 4-tier global garment taxonomy, PBR fabric physics, age-safety gates |
| **2** | **Appearance & Poses** | FACS micro-expressions, 16-category Pose Library, L/R hand studio, weighted A↔B pose blender |
| **3** | **Environment & Optics** | 8 world domains, stylized airflow physics, Kelvin lighting, full-frame focal & DOF solver |
| **4** | **Rig & Prompt Builder** | 13-axis quaternion retargeting, 24-bone auto-rig, multi-engine prompt compiler, Shot Lists |

---

## 🦴 24-Bone Auto-Rig

Volumetric medial-axis joint detection, mirror symmetry, seam-aware Laplacian weight smoothing, and automated deformation QA.

```mermaid
graph TD
    H[Hips / Pelvis] --> S[Spine → Chest → UpperChest]
    S --> N[Neck → Head]
    S --> LS[L Clavicle → UpperArm → ForeArm → Hand → Tip]
    S --> RS[R Clavicle → UpperArm → ForeArm → Hand → Tip]
    H --> LL[L UpLeg → Leg → Foot → ToeBase]
    H --> RL[R UpLeg → Leg → Foot → ToeBase]

    style H fill:#f59e0b,stroke:#fef3c7,color:#0f172a
    style S fill:#ef4444,stroke:#fee2e2,color:#ffffff
    style N fill:#ec4899,stroke:#fce7f3,color:#ffffff
    style LS fill:#38bdf8,stroke:#e0f2fe,color:#0f172a
    style RS fill:#10b981,stroke:#d1fae5,color:#0f172a
    style LL fill:#8b5cf6,stroke:#ede9fe,color:#ffffff
    style RL fill:#f97316,stroke:#ffedd5,color:#0f172a
```

---

## 📦 Formats & Exports

| Category | Supported Formats & Targets |
| :--- | :--- |
| **3D Import** | ![GLB](https://img.shields.io/badge/GLB%2FGLTF-1e293b?style=flat-square) ![FBX](https://img.shields.io/badge/FBX-1e293b?style=flat-square) ![OBJ](https://img.shields.io/badge/OBJ%2BMTL-1e293b?style=flat-square) ![STL](https://img.shields.io/badge/STL-1e293b?style=flat-square) ![3MF](https://img.shields.io/badge/3MF-1e293b?style=flat-square) ![USDZ](https://img.shields.io/badge/USDZ-1e293b?style=flat-square) ![PLY](https://img.shields.io/badge/PLY-1e293b?style=flat-square) ![DAE](https://img.shields.io/badge/DAE-1e293b?style=flat-square) ![3DS](https://img.shields.io/badge/3DS-1e293b?style=flat-square) |
| **Embeds** | ![Sketchfab](https://img.shields.io/badge/Sketchfab-0284c7?style=flat-square) ![Spline](https://img.shields.io/badge/Spline-6366f1?style=flat-square) ![Marmoset](https://img.shields.io/badge/Marmoset-0f172a?style=flat-square) |
| **Prompt Targets** | ![Universal](https://img.shields.io/badge/Universal%20Pro-0f172a?style=flat-square) ![Flux](https://img.shields.io/badge/Flux.1%20Dev%20%2F%20Kontext-0f172a?style=flat-square) ![MJ](https://img.shields.io/badge/Midjourney%20v6-0f172a?style=flat-square) ![SDXL](https://img.shields.io/badge/SDXL%20%2F%20ControlNet-0f172a?style=flat-square) ![ComfyUI](https://img.shields.io/badge/ComfyUI%20JSON-0f172a?style=flat-square) ![Imagen](https://img.shields.io/badge/Imagen%203-0f172a?style=flat-square) |
| **Exports** | ![GLB30](https://img.shields.io/badge/Animated%20GLB%20(30FPS)-10b981?style=flat-square) ![Vault](https://img.shields.io/badge/Portable%20HTML%20%26%20JSON%20Vault-38bdf8?style=flat-square) ![Shots](https://img.shields.io/badge/Shot%20List%20TXT%20%2F%20CSV-f59e0b?style=flat-square) |

---

## ⚡ Quick Start

Zero build step. Zero backend required.

```bash
# 1. Open directly in any modern WebGL2 browser
open Prompto.html

# — or serve locally for full ES Module / File System Access support —
npx serve .
```

---

## ⌨️ Studio Shortcuts

| Key | Action | Key | Action |
| :---: | :--- | :---: | :--- |
| <kbd>1</kbd> – <kbd>4</kbd> | Switch Workspace Domain | <kbd>Space</kbd> | Toggle 360° Turntable |
| <kbd>I</kbd> | Open Active Inspector | <kbd>F</kbd> | Toggle Stage Pedestal |
| <kbd>Ctrl</kbd>+<kbd>K</kbd> | Command Palette | <kbd>H</kbd> | Cinema Clean HUD |
| <kbd>Ctrl</kbd>+<kbd>Z</kbd> / <kbd>Y</kbd> | Undo / Redo | <kbd>?</kbd> | Shortcuts &amp; Guide |

---

<div align="center">
  <sub>Built as a self-contained, local-first 3D studio · IndexedDB + OPFS + Cloud Drive Vault Ready</sub>
</div>