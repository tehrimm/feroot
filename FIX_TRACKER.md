# Fix & Issue Tracker

Running log of changes made, issues fixed, and remaining items to tally and verify.

## Summary Tally

| Status | Count |
| --- | ---: |
| Fixed & Verified | 1 |
| Remaining (Open) | 0 |
| Pending Verification | 0 |
| **Total Tracked** | **1** |

## Fixed Issues

| ID | Issue | Location | Change Made | Verification | Status |
| --- | --- | --- | --- | --- | --- |
| FIX-001 | Stray ` bnnm` prefix before `from __future__ import annotations` caused 3 `invalid-syntax` errors in `ruff` (`1:1` unexpected indentation, `1:11` and `1:22` statement separator errors) | `tests/test_pki.py:1` | Removed leading ` bnnm` so line 1 reads `from __future__ import annotations` | `python -m ruff check --select E,F,W,B --ignore E501 feroot tests` exited with `0` (`All checks passed!`) | Fixed & Verified |

## Remaining Issues

_None currently open. Add new items here as checks or reviews report them, then move or update them as they are fixed and re-verified._

| ID | Issue | Location | Planned Fix | Status |
| --- | --- | --- | --- | --- |
| — | — | — | — | — |

## Notes

- After `FIX-001`, `git status -s` shows no uncommitted changes to tracked files (line 1 of `tests/test_pki.py` now matches HEAD).
- Only `ruff` (`--select E,F,W,B --ignore E501`) has been run and recorded so far. Other checks (e.g., `pytest`, `mypy`) have not been run in this log yet.
