# PROVENANCE — composition-runner baseline coordinate

This document records exactly what is known about the successor runner's
source, and nothing more. As of the import below, the source **is** in this
repository and the coordinate it came from is **publicly reachable**.

## Baseline coordinate (reachable)

- **Entrypoint (in this repository):** `interop/deliverable_b_runner.py`
- **Commit:** `f370f3a5ffabb83886fdcda45658ebac25124ec1`
- **Parent commit:** `bd355232673e146030b5b64b65ba5cc47d054bf5`
- **Source SHA-256 (of `deliverable_b_runner.py` at that commit):**
  `8e4606a10facc04a99a9fe3b03f8ed8c64ef0c000631a6c5f50a3a0bb8d0d5dc`
- **Ref:** `refs/heads/feat/deliverable-b-composition-runner-v0.6-prep`
- **Remote:** `https://github.com/tyche-institute/machine-mandate` — **public**,
  and the ref is **present on origin**. The commit is a single commit over
  `master`; nothing was rewritten or removed.

## Reachability answer — superseded, and how

The earlier record on this page said the bytes were "not fetchable by anyone
except Anton". That was true when written and is no longer true. The ref was
published to the public remote above on 1 August 2026, which is reachability
**option (1)** in the sense used on the review thread: reachable from another
remote, so the baseline is importable with provenance preserved rather than
reconstructed. This import is that import.

## Verifying this file from the coordinate, without trusting this repository

```
git clone https://github.com/tyche-institute/machine-mandate
cd machine-mandate
git fetch origin feat/deliverable-b-composition-runner-v0.6-prep
git cat-file -p f370f3a5ffabb83886fdcda45658ebac25124ec1:interop/deliverable_b_runner.py | sha256sum
# 8e4606a10facc04a99a9fe3b03f8ed8c64ef0c000631a6c5f50a3a0bb8d0d5dc
```

The same digest is what `sha256sum interop/deliverable_b_runner.py` returns
here. The two must agree; if they ever diverge, this repository is wrong and
the public coordinate is authoritative.

**What this import does not do:** it does not copy the commit history of
`machine-mandate` into this repository. The file is imported at its pinned
coordinate, and the history stays fetchable at the public remote, where it can
be inspected independently of anything committed here.

## Governance owners

| Role | Owner | Responsibility |
|---|---|---|
| Run controller / evidence custodian | Anton | Owns the baseline coordinate and its publication |
| Reviewing profile owner (AAC) | Steven | Reviews the composition-runner's interaction with the AAC profile |
| Reviewing profile owner (ORPRG) | Scott | Reviews the composition-runner's interaction with the ORPRG profile |

All three resolve against this same immutable coordinate.

## Boundary reminder

Non-evidentiary rehearsal scaffolding only. No final-run credential, no
manifest v0.6 content, no evidence-generating execution belongs in this
repository at any point. Repository access is not authorization, and this
import does not move any disposition on any party's record.
