<div align="center">

# Prompto 4.1
### Kinetix · Biomechanical Pose & Wardrobe Studio

**A browser-based 3D character workspace for model inspection, rigging, posing, wardrobe configuration and prompt authoring.**

![Version](https://img.shields.io/badge/version-4.1-0ea5e9?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Web%20%2F%20WebGL-334155?style=flat-square)
![Runtime](https://img.shields.io/badge/runtime-Three.js-111827?style=flat-square)

</div>

![Prompto studio overview](docs/images/prompto-overview.svg)

> The illustration above is a conceptual product graphic, not a captured application screenshot.

## What it does

- **3D asset intake** — local files and HTTP(S) model URLs.
- **Single-human workflow** — validates character slots for one human-like figure.
- **Kinetix rigging** — 19-bone auto-rig workflow and 13-axis kinematics.
- **Pose library** — 224 pose entries across categorized pose workflows.
- **Motion synthesis** — 12 built-in motion presets with behavior layers.
- **Wardrobe & anatomy** — configurable appearance, garment and body descriptors.
- **Prompt compiler** — Universal, Flux.1 Dev, Midjourney v6, SDXL/Pony and Imagen 3 formats.
- **Asset vault** — IndexedDB storage, optional OPFS/folder mirroring and backup export.
- **3D output** — animated GLB export and studio/asset backup options.

## Workflow

![Prompto workflow](docs/images/workflow.svg)

1. Import one primary model (add companion files when required).
2. Validate and inspect the mesh, materials and skeleton.
3. Retarget a compatible rig or prepare the model for Kinetix auto-rigging.
4. Configure pose, motion, wardrobe, camera and environment.
5. Compile a prompt or export supported assets/backups.

## Supported model formats

| Format | Extension |
|---|---|
| glTF Binary / glTF | `.glb`, `.gltf` |
| Autodesk FBX | `.fbx` |
| Wavefront OBJ | `.obj` |
| Stereolithography | `.stl` |
| 3D Manufacturing Format | `.3mf` |
| Universal Scene Description | `.usdz` |
| Polygon File Format | `.ply` |
| COLLADA | `.dae` |
| 3D Studio | `.3ds` |

Companion files can be used for dependencies such as OBJ material/texture files. URL imports must point to a supported model extension; remote hosting must permit browser access (CORS).

## Rigging & animation notes

- Existing humanoid skeletons can be mapped/retargeted where supported (including common Mixamo, Rigify, VRM and Unreal-style naming patterns).
- Auto-rigging estimates anatomical landmarks from mesh geometry. **Review and correct estimated landmarks before generating the rig.**
- Static meshes can be displayed and transformed, but cannot be articulated by the humanoid rig until a usable skeleton/rig is available.
- Breathing, gaze, weight sway, clavicle flow and floor grounding depend on a compatible humanoid rig. Eye blinking additionally requires compatible blink morph targets.
- A 19-bone schema is the application's target rig structure; it does not guarantee perfect deformation on every topology.

## Run locally

1. Download or clone this project.
2. Keep `index.html` and the `docs/` directory together.
3. Open `index.html` in a modern desktop browser with WebGL enabled.
4. Allow network access for the external libraries and fonts loaded by the page.
5. Open the asset manager and import a model or enter a supported model URL.

**Recommended:** serve the folder from `localhost` (for example, `python -m http.server 8000`) rather than relying on `file://`. Some browser APIs, folder access and storage capabilities require a secure context (`localhost` or HTTPS).

## Data & compatibility

- Asset records are stored in browser IndexedDB; OPFS and linked-folder mirroring are optional where supported.
- Browser storage is not a substitute for backups. Clearing site data can remove locally stored assets.
- Use the built-in JSON backup or self-contained HTML export to preserve work.
- Folder linking, persistent storage, remote URL loading and large-model performance vary by browser, device, permissions and hosting configuration.
- The page loads Three.js modules and supporting libraries from CDNs; an offline-first deployment requires bundling those dependencies separately.

## Technology

- HTML, CSS and JavaScript
- [Three.js](https://threejs.org/) for the WebGL 3D scene and model loaders/exporters
- [Tailwind CSS](https://tailwindcss.com/) CDN
- Google Fonts: Inter and JetBrains Mono

## Project structure

```text
.
├── index.html
├── README.md
└── docs/
    └── images/
        ├── prompto-overview.svg
        └── workflow.svg
```

## Important scope

Prompto is a **3D authoring and prompt-preparation tool**, not a full physics-based human simulator or a universal one-click rigging solution. Results depend on model topology, scale, orientation, skeleton quality, materials, browser support and available GPU resources. The single-human validation and auto-rigging workflow are heuristic and should be reviewed before production use.

---

<div align="center">

**Prompto 4.1 · Build, pose, inspect and author.**

</div>
