# Fix & Issue Tracker

Running log of changes made, issues fixed, and remaining items to tally and verify.

## Summary Tally

| Status | Count |
| --- | ---: |
| Fixed & Verified | 2 |
| Remaining (Open) | 10 |
| Pending Verification | 0 |
| **Total Tracked** | **12** |

## Fixed Issues

| ID | Issue | Location | Change Made | Verification | Status |
| --- | --- | --- | --- | --- | --- |
| FIX-001 | Stray ` bnnm` prefix before `from __future__ import annotations` caused 3 `invalid-syntax` errors in `ruff` (`1:1` unexpected indentation, `1:11` and `1:22` statement separator errors) | `tests/test_pki.py:1` | Removed leading ` bnnm` so line 1 reads `from __future__ import annotations` | `python -m ruff check --select E,F,W,B --ignore E501 feroot tests` exited with `0` (`All checks passed!`) | Fixed & Verified |
| ISS-002 | `_decode_basic_constraints` accepted `pathlen` without `cA=TRUE` (e.g. `SEQUENCE { INTEGER 0 }` or `SEQUENCE { BOOLEAN FALSE, INTEGER 0 }`), contrary to RFC 5280 §4.2.1.9 | `feroot/asn1.py:428` (`tests/test_asn1_fuzz.py:243`) | Added `if pathlen is not None and not is_ca: raise Asn1Error("pathLenConstraint in BasicConstraints requires cA=TRUE")` in `_decode_basic_constraints`; left explicit `BOOLEAN FALSE` (without `pathlen`) accepted for compatibility with existing test fixture (`tests/test_asn1_fuzz.py:103`). Added `test_basic_constraints_pathlen_requires_ca_true` covering valid and invalid cases. | `ruff` (CI rules) passed, `mypy feroot tests` passed (12 files), `tests.test_asn1_fuzz` passed (7 tests), `tests.test_pki` passed (24 tests) | Fixed & Verified |

## Remaining Issues

| ID | Issue | Location | Planned Fix | Status |
| --- | --- | --- | --- | --- |
| ISS-001 | `der_to_pem` uses `base64.encodebytes` (76-char lines) instead of RFC 7468 64-char PEM line wrapping | `feroot/asn1.py:155` | Wrap base64 output at 64 characters per line | Open |
| ISS-003 | `_read_tlv` high-tag-number loop has no sub-octet length cap (unlike `_decode_oid`'s 20-octet cap) | `feroot/asn1.py:170` | Cap high-tag-number octets (e.g., reject after 8–10 bytes with `Asn1Error`) | Open |
| ISS-004 | `_run` and `_run_with_cnf` duplicate ~28 lines of temp-dir/env/subprocess logic; `_run_with_cnf` passes an unused `tmpdir` argument to every caller; `_probe_binary` uses `encoding="ascii"` while `_run*` use `encoding="utf-8"` | `feroot/openssl.py:65`, `feroot/openssl.py:205`, `feroot/openssl.py:232` | Have `_run` delegate to `_run_with_cnf`, drop unused `tmpdir` arg if unneeded, and standardize config encoding to `utf-8` | Open |
| ISS-005 | `_validate_issuing_ca` checks expiration pre-sign only; slow keygen (e.g., SLH-DSA) near the exact boundary can produce a cert that slightly exceeds parent CA `notAfter` (noted by `# shortcut:` comment) | `feroot/pki.py:383` | Add post-sign `parsed.not_after <= issuer_not_after` check (or clamp/reject) and clean up on failure | Open |
| ISS-006 | `_resolve_cert_input` calls `store.require_initialized()` when a nonexistent file path is given without an initialized store, yielding `StoreError: PKI store is not initialized` instead of a file-not-found error | `feroot/pki.py:643` | Distinguish path-like inputs or include both file-not-found and uninitialized-store context in the error message | Open |
| ISS-007 | CLI `argparse` errors (e.g., missing/invalid flags) exit with code `2` (colliding with `PolicyError` exit code `2`) and print plain text to `stderr` even when `--json` is passed; global flags (`--json`, `--pki-dir`, `--openssl-bin`) are rejected before subcommands (e.g., `feroot --json list`) | `feroot/cli.py:23`, `feroot/cli.py:255` | Decide whether to document flag placement and/or handle JSON parse errors cleanly | Open |
| ISS-008 | Dual version source of truth: `"0.1.4"` is duplicated in `pyproject.toml` and `feroot/__init__.py`; `release.yml` validates the tag only against `pyproject.toml`, not `feroot.__version__` | `pyproject.toml:7`, `feroot/__init__.py:16`, `.github/workflows/release.yml:24` | Read version dynamically via `importlib.metadata.version("feroot")` or assert both match in `release.yml` | Open |
| ISS-009 | No `[tool.ruff]` or `[tool.mypy]` sections in `pyproject.toml`, so local runs don't automatically match CI's flags; Windows CI doesn't pin OpenSSL version in `choco install openssl` (Linux pins `3.5.6`); CI only tests Python `3.12` despite `requires-python = ">=3.11"` | `pyproject.toml`, `.github/workflows/ci.yml:25`, `.github/workflows/ci.yml:30`, `.github/workflows/ci.yml:68` | Add `[tool.ruff]`/`[tool.mypy]` config to `pyproject.toml`; optionally pin Windows OpenSSL and add Python `3.11`/`3.13` to CI matrix | Open |
| ISS-010 | `SECURITY.md` directs reporters to file public GitHub issues for security vulnerabilities rather than a private channel (e.g., GitHub Private Vulnerability Reporting) | `SECURITY.md:12` | Switch to private vulnerability reporting instructions if desired | Open |
| ISS-011 | 34 minor findings under extended `ruff` rules (`--select E,F,W,B,I,UP,SIM,C4,PIE,RET,RUF --ignore E501`): 12× `UP017` (`datetime.UTC`), 14× `SIM117` (nested `with`), 2× `SIM105` (`contextlib.suppress`), 2× `SIM102` (nested `if`), 2× `SIM112` (`PROGRAMFILES`), 1× `RUF022` (`__all__` sort), 1× `I001` (import wrap in `tests/test_pki.py`) | `feroot/__init__.py:18`, `feroot/asn1.py:369`, `feroot/openssl.py:141`, `feroot/pki.py:52,187,320,346,722,724,726`, `feroot/store.py:98,105,201,431,446`, `tests/test_asn1_fuzz.py:196,205,212`, `tests/test_pki.py` | Clean up selectively or via `ruff check --fix` if adopting the broader rule set | Open |

## Notes

- Baseline checks run on `2026-12-31`:
  - `python -m ruff check --select E,F,W,B --ignore E501 feroot tests` → passed (`0` errors).
  - `python -m mypy feroot tests` → passed (`Success: no issues found in 12 source files`).
  - `python -m unittest discover -s tests -v` → passed (`Ran 30 tests in 23.096s`, `OK`).
  - `python -m ruff check --select E,F,W,B,I,UP,SIM,C4,PIE,RET,RUF --ignore E501 feroot tests` → `34` minor style/modernization findings (`18` auto-fixable, `2` unsafe auto-fixes), tracked under `ISS-011`.
- After `FIX-001`, `git status -s` showed no uncommitted changes to tracked files (line 1 of `tests/test_pki.py` matched `HEAD`).
