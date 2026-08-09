# composition-runner

Dedicated repository for the successor composition-runner (cross-layer
orchestration between AAC and ORPRG). Split out from the AAC and ORPRG
profile repos per Scott's 2026-07-30 governance ruling, so all three owners
(Anton, Scott, Steven) can independently fetch and pin the same coordinate
without entangling review of this layer with either profile repo.

## Status

**Historical baseline imported; successor runner not implemented.** The file at
`interop/deliverable_b_runner.py` is the provenance-preserved baseline from
`tyche-institute/machine-mandate` commit `f370f3a5`. It is explicitly a
**HISTORICAL DEFECT-BEARING NON-EVIDENTIARY BASELINE — NOT THE SUCCESSOR
RUNNER**. See `docs/PROVENANCE.md` for the source coordinate, SHA-256 value,
and an independent verification recipe.

## Boundary

- Composition-runner work remains **non-evidentiary rehearsal only**.
- No final-run credential, no manifest v0.6 content, no evidence-generating
  execution — all NOT AUTHORIZED per Scott until further notice.
- Visibility: **private** by default. Final public flip is a separate
  operator (Steven) decision, not made by this scaffold.

## Governance

- **Anton** — run controller / evidence custodian
- **Steven** — reviewing profile owner (AAC)
- **Scott** — reviewing profile owner (ORPRG)

All three resolve against the same immutable coordinate recorded in
`docs/PROVENANCE.md`.
