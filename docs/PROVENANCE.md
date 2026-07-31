# PROVENANCE — composition-runner baseline coordinate

This document records exactly what is known about the successor runner's
source, and nothing more. It does **not** assert that the source has been
imported into this repository — it has not.

## Known coordinate

- **Entrypoint (in Anton's tree):** `interop/deliverable_b_runner.py`
- **Commit:** `f370f3a5ffabb83886fdcda45658ebac25124ec1`
- **Parent commit:** `bd355232...` (full parent hash not yet supplied — see TODO)
- **Source SHA (of `deliverable_b_runner.py` at that commit):**
  `8e4606a10facc04a99a9fe3b03f8ed8c64ef0c000631a6c5f50a3a0bb8d0d5dc`
- **Anton's local ref:** `refs/heads/feat/deliverable-b-composition-runner-v0.6-prep`
- **Associated remote:** `git@github.com:tyche-institute/machine-mandate.git`
  — the ref is confirmed **absent from origin** (`git ls-remote` does not
  show it). This is an **unpublished local commit**, not rewritten or
  removed history.

## Reachability answer (Anton, 2026-07-30)

Anton confirmed:

1. Commit `f370f3a5...` is an unpublished local commit on his machine, not
   rewritten history — its parent (`bd355232...`) and the commit itself
   simply were never pushed to `origin` at `tyche-institute/machine-mandate`.
2. `interop/deliverable_b_runner.py` at `f370f3a5...` is **byte-identical**
   to the file already archived in this workspace's v04 rehearsal record:
   `rehearsal-20260727-v04/inputs/runner-source/deliverable_b_runner.py`.
3. That archived copy recomputes to source SHA
   `8e4606a10facc04a99a9fe3b03f8ed8c64ef0c000631a6c5f50a3a0bb8d0d5dc`,
   matching the pinned value above.

**Net effect:** the runner source is verified to exist and its hash is
confirmed, but the bytes are not fetchable by anyone except Anton — this
workspace does not hold a local copy of the v04 archive either, so no
import has been performed here.

## Governance owners

| Role | Owner | Responsibility |
|---|---|---|
| Run controller / evidence custodian | Anton | Holds the only fetchable copy of the runner source; supplies it (push or hand-off) for baseline import |
| Reviewing profile owner (AAC) | Steven | Reviews the composition-runner's interaction with the AAC profile |
| Reviewing profile owner (ORPRG) | Scott | Reviews the composition-runner's interaction with the ORPRG profile |

All three resolve against this same immutable coordinate.

## TODO — blocking baseline import

This repository is **awaiting Anton** to supply the actual
`deliverable_b_runner.py` source bytes before the provenance-preserved
baseline import can happen. Either of the following unblocks it:

1. Anton pushes his ref (`refs/heads/feat/deliverable-b-composition-runner-v0.6-prep`,
   commit `f370f3a5ffabb83886fdcda45658ebac25124ec1`) somewhere fetchable
   (e.g. this repo, or a remote the import can pull from), **or**
2. Anton hands over the SHA-pinned file directly
   (`8e4606a10facc04a99a9fe3b03f8ed8c64ef0c000631a6c5f50a3a0bb8d0d5dc`).

**Explicit non-actions:** do not fabricate, guess, or reconstruct the file
content. Do not attempt to recreate `f370f3a5...`'s history from the parent
hash or any other means. Once bytes arrive via (1) or (2), the import must
preserve and bind provenance to this exact coordinate — either by importing
Anton's real commit history (path 1) or by importing the exact archived
bytes as a provenance-preserved baseline bound to the source SHA above
(path 2, if Anton does not push).

## Boundary reminder

Non-evidentiary rehearsal scaffolding only. No final-run credential, no
manifest v0.6 content, no evidence-generating execution belongs in this
repository at any point.
