# Reference Baseline Policy

## Acquisition Policy

If official readable source is unavailable, select closest clean readable open implementation and document provenance.

## Provenance Record Template

- Source name:
- Source URL:
- License:
- Commit/tag used:
- Readability status:
- Known deviations from RaindropFX behavior:
- Rationale for selection:

## Freeze Policy

After human approval, reference behavior is frozen.

Allowed edits:

- Harness integration shims
- Build tooling compatibility wrappers

Disallowed edits:

- Visual behavior modifications
- Parameter tuning that changes motion language/feel

## Human Approval Gate

Human must run the baseline and approve:

- Visual look
- Motion language
- Aesthetic feel
- Baseline frame-speed acceptability

If not approved, baseline is replaced and approval restarts.

## Approval Artifact

- Durable record: `docs/architecture/reference-baseline-approval.md`

## Architecture Archaeology Artifact

- Stage A/B findings: `docs/architecture/raindropfx-archaeology-stage-a-b.md`

## Reconstruction And Handoff Artifact

- Reconstruction and MistyOS handoff: `docs/architecture/reconstruction-handoff.md`
