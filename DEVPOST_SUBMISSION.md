# BakeBuild Studio Devpost Submission

## Elevator pitch

BakeBuild Studio is a zero-dependency browser CAD workbench that turns four small design ideas into watertight millimetre solids, then proves their geometry with printable tolerance audits and deterministic STEP and STL exports. It is a tiny manufacturing notebook that runs completely locally.

## Links

- Live Demo: https://aariv.xyz/bakebuild-studio/
- Repository: https://github.com/draarivpatel-ui/bakebuild-studio

## 30-second judge demo script

1. **0 to 5 seconds:** Open the live demo, read the one-sentence problem statement above the fold, and click the 1-click `Run 30s Judge Demo` button once.
2. **5 to 12 seconds:** Point to the live proof card. It is not static copy: the button selects the Hex Gear Logic Gate stress case, regenerates the real mesh, recomputes its volume, facet count, Euler characteristic, manifold census, nozzle-ratio probe, PETG mass, and SHA-256 audit verification.
3. **12 to 19 seconds:** Drag the canvas to orbit and scroll to zoom. The viewport is showing the same computed triangle geometry reported in the proof card. Click `Reset view` if time permits.
4. **19 to 25 seconds:** Scroll to the `Manifold & Tolerance Audit Lab`. The demo has already set the 0.6 mm nozzle, PETG filament, and 1.2 mm probe, so the comparator table, true-millimetre cross-section, ratio chart, and digest are synchronized.
5. **25 to 30 seconds:** Click `Verify digest` and `Tamper demo`, or download `.step` and `.stl`. The digest verifies the canonical payload, the tamper control catches a one-millimetre mutation, and exports come from the live engine.

## Inspiration

Cookie cutter files are often flat outlines with unknown wall thickness and no evidence that they form printable solids. We wanted the opposite: a small, inspectable kernel where every contour, wall band, hole, export byte, and audit number can be traced back to deterministic geometry.

## What it does

The workbench ships three custom cookie cutters and one keyring. Each cutter is a hollow three-band solid with a 0.8 mm cutting lip, a 2.0 mm wall, and a 5.0 mm top rim inside a 100 mm envelope. The FuseRing keyring is a flat-bottomed 4 mm solid with a through hole circumscribed around a clear 6 mm circle. The browser renders the actual mesh, reports validation rules, downloads STEP and STL, and provides a manifold and tolerance audit lab with nozzle sweeps, filament mass estimates, cross-sections, digest-stamped exports, and shareable state.

## How we built it

`cad-engine.js` is a dependency-free classic script that samples deterministic polar profiles, computes true parallel line offsets, welds shared ring vertices, assembles closed planar faces, validates the resulting solid, and writes AP214-style STEP plus ASCII STL. `cad-lab.js` adds topology comparison, nozzle-ratio analysis, canonical state serialization, a strict bookmark codec, pure JavaScript SHA-256, and formula-safe CSV export. `app.js` renders the mesh on a 2D canvas with CPU depth sorting and wires the audit lab without a build system or network calls.

## Challenges

A naive extrusion leaves duplicate ring vertices and internal sector seams, so the first challenge was constructing a genuinely closed shell with consistent winding. The second was wall thickness: radial scaling only looks like an offset, while correct parallel offsets require adjacent edge-line intersections and careful collinear fallbacks. STEP export added another layer because entity references, planar faces, units, product metadata, and a single closed shell all have to agree. Finally, deterministic text output required stable ordering, fixed timestamps, controlled numeric formatting, and byte-level regeneration checks.

## Accomplishments

- Four watertight genus-1 solids with zero boundary, non-manifold, flipped, or degenerate mesh edges in the validation suite.
- True parallel-offset cutter bands at the specified lip, wall, and rim dimensions.
- Byte-identical deterministic STEP, STL, and manifest regeneration through `node cli.js`.
- Browser downloads generated from the same live model shown in the canvas.
- A lab that combines topology metrics, print nozzle ratios, true-scale cross-sections, filament mass, audited exports, tamper detection, and strict state bookmarks.
- Broad automated coverage across geometry, export parsing, DOM behavior, hardening, adversarial regressions, and compliance scanning.

## What we learned

Manufacturing credibility comes from invariants, not screenshots. Euler characteristic, wound normals, exact offsets, and byte-stable files communicate much more than a polished render. We also learned that a small kernel can be explainable if every abstraction is kept close to the geometry and every export is treated as a testable artifact.

## What's next

The next step is curved spline silhouettes with analytic offsets, followed by optional coarser STL facet budgets, swept-width probes that regenerate full solids, slicer-specific feature checks, and physical print-fit trials. Food-contact safety and manufacturing readiness still require independent real-world testing.

## Assistance disclosure

Artificial intelligence pair-programming support helped draft and revise implementation text under human direction. The author retained final control and reviewed the resulting code, tests, and documentation before submission.

## Local verification

Use Node 18 or newer. The exact local test command verified in the repository is:

```sh
npm test
```

The direct equivalent is `node --test tests/*.test.js`. Run `npm run build` or `node cli.js` to regenerate the export artifacts deterministically.
