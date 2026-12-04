# Prompto 1.0

Prompto is a browser-based 3D fashion studio and prompt-workflow interface. It provides an interactive Three.js viewport, studio controls, prompt-generation tools, and a local 3D asset manager.

## Run locally

Because the app uses JavaScript modules and an import map, open it through a local HTTP server rather than `file://`.

With Python installed:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Publish with GitHub Pages

1. Create a GitHub repository.
2. Upload `index.html`, `README.md`, and `.gitignore` to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for the Pages deployment and open the URL shown in the Pages settings.

The entry file is named `index.html` (lowercase), as expected by GitHub Pages.

## Dependencies and browser requirements

- Three.js and its example loaders are loaded from jsDelivr using an import map.
- Tailwind CSS is loaded from its CDN.
- Inter and JetBrains Mono fonts are loaded from Google Fonts.
- A modern browser with JavaScript modules and WebGL support is recommended.
- An internet connection is required for the CDN-hosted libraries, styles, and fonts.

The Content Security Policy includes hashes for the two inline script blocks in `index.html`. If you edit either inline block, regenerate its corresponding SHA-256 hash in the policy or the browser will block that script.

## 3D assets and browser storage

Imported assets are stored locally in the browser using IndexedDB. They are not automatically uploaded to GitHub or synchronized between devices. Use the app's backup/export controls to create portable copies and keep independent backups of important assets. URL-based assets must remain publicly reachable and may be subject to CORS restrictions.

## Notes before public release

- This repository contains the app's HTML only; it does not include user-imported 3D models or image assets.
- Add a license file only after choosing a license that matches how you want others to use the project.
- Test the deployed site on desktop and mobile browsers, especially WebGL rendering, file import/export, and persistent storage.

## Project structure

```text
.
├── index.html
├── README.md
└── .gitignore
```
