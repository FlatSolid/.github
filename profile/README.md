# FlatSolid

**Skip CAD. Turn flat 2D art, vectors & photos straight into watertight 3D-printable files — 100% locally in your browser.**

[![Website](https://img.shields.io/badge/web-flatsolid.org-111827?style=flat-square)](https://flatsolid.org)
[![License](https://img.shields.io/badge/license-MIT-10b981?style=flat-square)](https://github.com/FlatSolid)
[![npm org](https://img.shields.io/badge/npm-@flatsolid-cb3837?style=flat-square)](https://www.npmjs.com/org/flatsolid)

FlatSolid builds small, focused, MIT-licensed browser-native TypeScript & WebAssembly engines for **no-CAD 3D fabrication**. Every package runs client-side with zero mandatory server uploads, strict permissive licensing (zero GPL/AGPL, zero CC-BY-NC), and watertight printability verification.

---

## Open-Source Packages

| Package | npm | What it solves | Live Demo |
| :--- | :--- | :--- | :--- |
| **[`bg-remove`](https://github.com/FlatSolid/bg-remove)** | [`@flatsolid/bg-remove`](https://www.npmjs.com/package/@flatsolid/bg-remove) | 100% MIT / Apache-2.0 in-browser background removal (`U²-Netp`, `IS-Net`, `BiRefNet_lite` via WebGPU/WASM) with raw `Float32Array` alpha matte output. Zero AGPL, zero uploads. | [Try live →](https://svgtostl.org/image-to-stl) |
| **[`stl-compress`](https://github.com/FlatSolid/stl-compress)** | [`@flatsolid/stl-compress`](https://www.npmjs.com/package/@flatsolid/stl-compress) | Dual-engine browser STL compressor & watertight decimator: lossless ASCII→Binary conversion (-75%+) + `meshoptimizer` WASM `LockBorder` simplification to fit Tinkercad's `<25 MB & <300k tris` limit in milliseconds. | [Try live →](https://svgtostl.org/compress-stl) |
| **[`photo-relief`](https://github.com/FlatSolid/photo-relief)** | [`@flatsolid/photo-relief`](https://www.npmjs.com/package/@flatsolid/photo-relief) | Turn photos into watertight 3D-printable bas-reliefs & engraved stamps locally in the browser using WebGPU `Depth Anything V2 Small` + 2-level CG Poisson surface integration. | [Try live →](https://svgtostl.org/image-to-stl) |

### Coming Next

- **`svg-to-mesh`** (`@flatsolid/svg-to-mesh`) — SVG paths & Clipper2 boolean welding straight to 100% watertight Binary STL & multicolor 3MF.
- **`stl-to-svg`** (`@flatsolid/stl-to-svg`) — Orthographic STL projection to 1:1 mm laser-cutting closed SVGs & HLR blueprints.
- **`font-weld`** (`@flatsolid/font-weld`) — Auto-weld cursive OpenType scripts into single-piece 3D-printable & laser-cuttable contours.

---

## Design Principles

1. **No-CAD First** — Replace 10-step CAD tutorials with deterministic, single-purpose browser engines.
2. **Small, Composable Packages** — Install only the engine you need (`npm install @flatsolid/<pkg>`), with zero bloated monoliths.
3. **100% Local & Private** — Heavy geometry and ONNX WebGPU/WASM inference run inside browser Web Workers; user files never need to leave the device.
4. **Commercially Safe Open Source** — Strictly MIT / Apache-2.0 / BSD / ISC code and model weights. Every repository ships an automated license audit gate in CI.
5. **Watertight by Default** — 3D outputs are checked for open edges, non-manifold edges, and degenerate triangles before hitting the slicer.

---

## Ecosystem & Powered By FlatSolid

- **[flatsolid.org](https://flatsolid.org)** — Open-source brand portal, documentation, and algorithm benchmarks.
- **[svgtostl.org](https://svgtostl.org)** — Free browser-local 3D printing utility suite powered by FlatSolid engines.
