# Contributing to FlatSolid

Thanks for your interest in contributing to **FlatSolid**!

## Core Requirements

1. **Permissive Commercial Licensing Only**: All code, dependencies, and model weights must use permissive open-source licenses (`MIT`, `Apache-2.0`, `BSD-3-Clause`, `ISC`, or `Zlib`). Copyleft (`GPL`, `AGPL`, `LGPL`) and non-commercial (`CC-BY-NC`) assets are strictly disallowed.
2. **Browser-Local First**: Engines must run deterministically in modern browsers (and Node.js where applicable) with zero mandatory backend calls.
3. **Pass All Local Gates**: Before opening a PR, run `npm run ci` in the repository and ensure typecheck, unit tests, license/leak audit, and build all pass with zero warnings.
