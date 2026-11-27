# freecad

A local fork of FreeCAD used as the checkout for CAD tooling experiments.

**Reviewed 2026-11-27** · 2026-11-26 → 2026-11-26 · 2 commits

- **What it is** — upstream FreeCAD tree pinned to two recent FEM and BIM commits
- **Focus** — keeping a real parametric modeler available for C++ and Python integration work
- **Learning outcome** — navigating OpenCASCADE geometry, Coin3D scene graphs and the Python API in a production source tree
- **Innovation** — Pixi tasks own configure, build, test and launch, so the large CMake tree stays reproducible per machine
- **Build** — one-day build, 2 commits

## Screenshots / evidence

No captured visual surface — the Part Design image named by the original README is missing from this checkout.

## Run

No local run command in the source README; build steps point to the Developers Handbook.

## Details

- The two commits are upstream work: FEM frequency precision and BIM addon-workbench cleanup
- `version.json` is the single version source propagated through CMake and `sync_version.py`
