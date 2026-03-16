# RaindropFX Reconstruction

Readable, commented, and experimentally mapped reconstruction of a RaindropFX-style rain-on-glass baseline.

## Status

- Reconstructed so far: baseline runtime integration, frozen readable source snapshot, provenance records, and runnable baseline page.
- Experimentally mapped so far: Stage C Batch 1 motion controls, Batch 2 morphology controls, Batch 3 optical/compositing controls.
- Still incomplete: broader scenario matrix, additional hardware/browser reproducibility sweeps, and deeper extension prototypes.

## Repository scope

This repository is a donor/reference reconstruction project.

It is intended to preserve and explain one effect family and provide reproducible evidence for understanding and reuse.

It is not a general wet-surface engine and is not positioned as a final extensible simulation architecture.

## What we learned

- The effect separates cleanly into three coupled layers: motion, morphology, and optics/compositing.
- Motion controls define cadence and directional feel more than topology.
- Morphology controls define streak continuity, coalescence, and blob structure.
- Optical controls determine whether morphology reads as convincing water-on-glass.
- A compact subset of controls carries most visible behavior:
  - Motion: gravity, slipRate, motionInterval
  - Morphology: trailDropSize, colliderSize, trailDistance
  - Optics: smoothRaindrop, raindropCompose, refractBase/refractScale

## What this project is

A technical reconstruction package containing:

- Readable baseline runtime integration under src/reference.
- Frozen upstream reference source snapshots under src/reference/frozen.
- Archaeology findings and variable-to-effect maps under docs/architecture.
- Curated Stage C evidence artifacts under artifacts/curated.
- Stage C experiment scripts under tools/scripts.

## Why this exists

RaindropFX-style effects are visually strong but difficult to extend safely without mechanism-level documentation.

This project turns implicit behavior into explicit evidence-backed mapping so developers can reason about changes without blind tuning.

## Engine organization: motion, morphology, optics

### Motion layer

Primary concern: how droplets move over time.

Common controls: gravity, slip behavior, motion interval, directional perturbation.

Observed role: changes cadence/feel without directly redefining merge topology.

### Morphology layer

Primary concern: what droplet structures exist.

Common controls: trail distance, trail offspring size/density/spread, merge/collision radius.

Observed role: governs streak identity, merge frequency, and pooling tendencies.

### Optical/compositing layer

Primary concern: how generated structure is perceived.

Common controls: refraction base/scale, edge smoothing, eraser behavior, compose mode.

Observed role: controls visual legibility/realism rather than underlying motion or merge mechanics.

## How to run

Requirements:

- Node.js 20+
- npm
- Browser with WebGL2 support

Commands:

1. npm install
2. npm run typecheck
3. npm run dev
4. Open /reference-baseline.html in the Vite server URL (for example, http://127.0.0.1:5173/reference-baseline.html).

Note:

- If port 5173 is already in use, Vite will choose another port. Use the URL printed by `npm run dev` and append `/reference-baseline.html`.

Useful scripts:

- npm run telemetry:baseline
- npm run experiment:motion-batch1
- npm run experiment:morphology-batch2
- npm run experiment:optical-batch3

## How to experiment with parameters

Two supported workflows:

1. Manual URL overrides on /reference-baseline.html with one-variable-at-a-time changes.
2. Scripted Stage C batch runs under tools/scripts for repeatable low/current/high comparisons.

Recommended discipline:

- Keep background and capture window fixed per batch.
- Change one variable at a time.
- Record each run with summary output and selected representative artifacts.

## Docs to read first

1. docs/architecture/raindropfx-archaeology-stage-a-b.md
2. docs/architecture/raindropfx-variable-effect-map.md
3. docs/architecture/raindropfx-variable-effect-map-batch2.md
4. docs/architecture/raindropfx-variable-effect-map-batch3.md
5. docs/architecture/reconstruction-handoff.md

## Who this is useful for

- Graphics engineers analyzing rain-on-glass behavior architecture.
- Technical artists tuning behavior with predictable outcomes.
- Engine developers extracting donor/reference patterns.
- Researchers who need readable baseline evidence and reproducible experiments.

## What this is not intended to be

- Not a production-ready general wet-surface platform.
- Not a full physically based fluid solver.
- Not a canonical shared-surface extensibility architecture.

## Provenance and licensing

Source provenance is documented at src/reference/provenance.md.

Frozen upstream sources are preserved with original notices under src/reference/frozen, including LICENSE.upstream and README.upstream.md files from upstream packages.

This repository adds reconstruction and analysis material but does not replace upstream licensing obligations. Any redistribution should preserve upstream attribution and license terms included in the frozen source directories.

## Extensibility and donor/reference use

Recommended use:

- Treat this repository as a donor/reference baseline and mechanism map.
- Reuse documented control semantics and rendering insights in new architectures.
- Validate architectural assumptions against the evidence set before reimplementation.

Avoid using this repository as a claim of complete generalized wet-surface architecture.
