# FlatSolid

**Skip CAD. Turn flat 2D art, vectors & photos straight into watertight 3D-printable files — 100% locally in your browser.**

[![Website](https://img.shields.io/badge/web-flatsolid.org-111827?style=flat-square)](https://flatsolid.org)
[![License](https://img.shields.io/badge/license-MIT-10b981?style=flat-square)](https://github.com/FlatSolid)
[![npm org](https://img.shields.io/badge/npm-@flatsolid-cb3837?style=flat-square)](https://www.npmjs.com/org/flatsolid)

FlatSolid builds small, focused, MIT-licensed browser-native TypeScript & WebAssembly engines for **no-CAD 3D fabrication**. Every package runs client-side with zero mandatory server uploads, strict permissive licensing (zero GPL/AGPL, zero CC-BY-NC), and watertight printability verification.

---

## Open-Source Packages (6 MIT Engines)

| Package | npm | What it solves | Live Demo |
| :--- | :--- | :--- | :--- |
| **[`bg-remove`](https://github.com/FlatSolid/bg-remove)** | [`@flatsolid/bg-remove`](https://www.npmjs.com/package/@flatsolid/bg-remove) | 100% MIT / Apache-2.0 in-browser background removal (`U²-Netp`, `IS-Net`, `BiRefNet_lite` via WebGPU/WASM) with raw `Float32Array` alpha matte output. Zero runtime deps, zero uploads. | [Demo →](https://flatsolid.github.io/bg-remove/) |
| **[`stl-compress`](https://github.com/FlatSolid/stl-compress)** | [`@flatsolid/stl-compress`](https://www.npmjs.com/package/@flatsolid/stl-compress) | Dual-engine browser STL compressor & watertight decimator: lossless ASCII→Binary conversion (-79.2%) + `meshoptimizer` WASM `LockBorder` simplification to fit `<25 MB & <300k tris` in milliseconds. | [Demo →](https://flatsolid.github.io/stl-compress/) |
| **[`photo-relief`](https://github.com/FlatSolid/photo-relief)** | [`@flatsolid/photo-relief`](https://www.npmjs.com/package/@flatsolid/photo-relief) | Zero-dependency TypeScript engine turning photos into watertight 3D-printable bas-reliefs & engraved stamps locally via WebGPU `Depth Anything V2 Small` + 2-level CG Poisson integration. | [Try live →](https://svgtostl.org/image-to-stl) |
| **[`svg-to-mesh`](https://github.com/FlatSolid/svg-to-mesh)** | [`@flatsolid/svg-to-mesh`](https://www.npmjs.com/package/@flatsolid/svg-to-mesh) | Deterministic SVG path flattening, `<clipPath>` clipping, Clipper2 boolean welding & wall offsets straight to 100% watertight Binary STL & multicolor 3MF (works in browser & plain Node.js). | [Try live →](https://svgtostl.org) |
| **[`stl-to-svg`](https://github.com/FlatSolid/stl-to-svg)** | [`@flatsolid/stl-to-svg`](https://www.npmjs.com/package/@flatsolid/stl-to-svg) | Zero-Three.js orthographic STL projection to closed 1:1 mm laser-cutting SVGs, HLR engineering blueprints & >200k-triangle raster silhouette fallback (`90.85 KiB` Worker). | [Demo →](https://flatsolid.github.io/stl-to-svg/) |
| **[`font-weld`](https://github.com/FlatSolid/font-weld)** | [`@flatsolid/font-weld`](https://www.npmjs.com/package/@flatsolid/font-weld) | Zero-Three.js OpenType & cursive script auto-welder (Clipper2 boolean union + auto-bridge/backing) producing single-piece 1:1 mm laser SVGs & 0/0/0 watertight Binary STLs. | [Try live →](https://svgtostl.org/text-to-stl) |

---

## Design Principles

1. **No-CAD First** — Replace 10-step CAD tutorials with deterministic, single-purpose browser engines.
2. **Small, Composable Packages** — Install only the engine you need (`npm install @flatsolid/<pkg>`), with zero bloated monoliths.
3. **100% Local & Private** — Heavy geometry and ONNX WebGPU/WASM inference run inside browser Web Workers; user files never need to leave the device.
4. **Commercially Safe Open Source** — Strictly permissive licenses (`MIT`, `Apache-2.0`, `BSD-3-Clause`, `ISC`, `Boost-1.0`). Every repository ships an automated `npm run verify:licenses` gate in CI.
5. **Watertight by Default** — 3D outputs are verified for `0` open edges, `0` non-manifold edges, and `0` degenerate triangles before hitting the slicer.

---

## Ecosystem & Powered By FlatSolid

- **[flatsolid.org](https://flatsolid.org)** — Open-source brand portal, package guides, commercial license policy, and verified benchmarks.
- **[svgtostl.org](https://svgtostl.org)** — Free browser-local 3D printing utility suite powered by FlatSolid engines.
