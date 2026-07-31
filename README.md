# composition-runner

Dedicated repository for the successor composition-runner (cross-layer
orchestration between AAC and ORPRG). Split out from the AAC and ORPRG
profile repos per Scott's 2026-07-30 governance ruling, so all three owners
(Anton, Scott, Steven) can independently fetch and pin the same coordinate
without entangling review of this layer with either profile repo.

## Status

**Repo scaffold only — no runner source imported yet.** See
`docs/PROVENANCE.md` for the full known coordinate and the exact TODO
blocking baseline import.

## Boundary

- Public composition-runner, **non-evidentiary rehearsal only**.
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
