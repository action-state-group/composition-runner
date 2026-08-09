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

Nothing else has been imported: the tree is this README, `docs/PROVENANCE.md`,
and that one file. No successor implementation, no tests, no manifest content.
The defect localised on the review thread is still in the baseline exactly as
imported — `interop/deliverable_b_runner.py:597` takes the runtime agent from
`AEP["sub"]` rather than enforcing the cross-layer rule. It is not fixed here,
and importing the file did not make it a candidate for any run.

## Verifying the baseline without trusting this repository

The baseline is pinned to a coordinate on a **public** remote, so any owner can
check the bytes without relying on this repository's own claims about them:

```
git clone https://github.com/tyche-institute/machine-mandate
cd machine-mandate
git fetch origin feat/deliverable-b-composition-runner-v0.6-prep
git cat-file -p f370f3a5ffabb83886fdcda45658ebac25124ec1:interop/deliverable_b_runner.py | sha256sum
# 8e4606a10facc04a99a9fe3b03f8ed8c64ef0c000631a6c5f50a3a0bb8d0d5dc
```

`sha256sum interop/deliverable_b_runner.py` in this repository must return the
same digest. If the two ever diverge, this repository is wrong and the public
coordinate is authoritative. `docs/PROVENANCE.md` carries the full coordinate,
including the parent commit, and the record of what this import does and does
not copy.

## Boundary

- Composition-runner work remains **non-evidentiary rehearsal only**.
- No final-run credential, no manifest v0.6 content, no evidence-generating
  execution — all NOT AUTHORIZED per Scott until further notice.
- Repository access is not authorization, and the import moves no disposition
  on any party's record.
- Visibility: **private** by default. Final public flip is a separate
  operator (Steven) decision, not made here.

## Governance

- **Anton** — run controller / evidence custodian
- **Steven** — reviewing profile owner (AAC)
- **Scott** — reviewing profile owner (ORPRG)

All three resolve against the same immutable coordinate recorded in
`docs/PROVENANCE.md`.

Whether this repository is the long-term home for a cross-layer runner none of
the three owners owns alone is an **open question** — raised by Steven when
access was granted and re-raised by him on 2026-08-08. It is Anton's to answer,
it is deliberately left open here, and nothing in this file should be read as
settling it either way.
