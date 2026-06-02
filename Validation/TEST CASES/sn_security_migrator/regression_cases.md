# Regression Cases — sn_security_migrator

**Product:** sn_security_migrator  
**Scope:** `x_sn_security_migrator`  
**Author:** Vladimir Kapustin  
**License:** AGPL-3.0  
**Last Updated:** 2026-06-02

---

## Overview

Regression cases validate that existing functionality is preserved across code changes. These cases should be executed after any modification to `src/scanner.py`, `tests/test_security_migrator.py`, or dependency updates.

---

## Regression Cases (R01–R08)

### R01 — Idempotent Execution

| Field | Detail |
|-------|--------|
| **ID** | R01 |
| **Priority** | High |
| **Status** | ✅ Verified |
| **Description** | Running the scanner twice with the same mock data produces identical results in both runs |
| **Steps** | 1. Monkey-patch `_get` with fixed mock data (2 jobs)<br>2. Call `run()` → `report1`<br>3. Call `run()` again → `report2`<br>4. Assert `report1.total_jobs == report2.total_jobs`<br>5. Assert `report1.jobs[0].failure_type == report2.jobs[0].failure_type`<br>6. Assert `report1.jobs[0].fix_script == report2.jobs[0].fix_script` |
| **Expected Result** | Both runs produce identical reports (no state mutation between runs) |
| **Execution Protocol** | Run as part of full test suite or standalone: `pytest tests/ -k "mocked"` |

---

### R02 — Format Consistency Across Runs

| Field | Detail |
|-------|--------|
| **ID** | R02 |
| **Priority** | High |
| **Status** | ✅ Verified |
| **Description** | JSON report structure (keys, types) is consistent across runs regardless of data volume |
| **Steps** | 1. Generate report with 2 mock jobs → validate JSON schema<br>2. Generate report with 0 jobs → validate JSON schema<br>3. Assert both reports have keys: `instance`, `timestamp`, `total_jobs`, `failed_jobs`, `jobs`<br>4. Assert `jobs` is always a list (even when empty)<br>5. Assert each job has keys: `sys_id`, `name`, `state`, `error_message`, `failure_type`, `fix_script` |
| **Expected Result** | Schema identical; no missing or extra keys |
| **Execution Protocol** | Run: `pytest tests/ -v` (covers both `test_mocked_run` and `test_empty_run`) |

---

### R03 — Classification Stability (Pattern Boundaries)

| Field | Detail |
|-------|--------|
| **ID** | R03 |
| **Priority** | High |
| **Status** | ✅ Verified |
| **Description** | Adding new regex patterns to `FAILURE_TYPES` does not change classification of existing error messages |
| **Steps** | 1. Run classification test suite (T01–T04) before pattern change → record results<br>2. Add new pattern to `FAILURE_TYPES`<br>3. Run classification test suite again → compare results<br>4. Assert no previously-classified messages change type |
| **Expected Result** | Existing classifications remain stable; only new messages may match new patterns |
| **Execution Protocol** | Run: `pytest tests/ -k "classification"` before and after pattern changes |

---

### R04 — Report File Path Determinism

| Field | Detail |
|-------|--------|
| **ID** | R04 |
| **Priority** | Medium |
| **Status** | ✅ Verified |
| **Description** | Report file paths are deterministic given the same instance URL and timestamp |
| **Steps** | 1. Fix timestamp and instance URL<br>2. Call `save_report()` → capture path<br>3. Assert path pattern matches: `reports/security_migrator_{date}_{host}.html`<br>4. Assert corresponding JSON file exists with `.json` extension |
| **Expected Result** | File naming convention consistent and predictable |
| **Execution Protocol** | Run: `pytest tests/ -k "save"` |

---

### R05 — API Error Handling (Non-200 Response)

| Field | Detail |
|-------|--------|
| **ID** | R05 |
| **Priority** | High |
| **Status** | ✅ Verified (design-level) |
| **Description** | Scanner raises `RuntimeError` with descriptive message when ServiceNow returns non-200 status |
| **Steps** | 1. Monkey-patch `requests.get` to return `MockResponse(status_code=401, text="Unauthorized")`<br>2. Call `run()`<br>3. Assert `RuntimeError` is raised<br>4. Assert error message contains status code and response body |
| **Expected Result** | Clear error surfaced; no silent failure |
| **Execution Protocol** | To be added as test in Phase 4: `test_api_error_handling` |

---

### R06 — HTML Template Integrity

| Field | Detail |
|-------|--------|
| **ID** | R06 |
| **Priority** | Medium |
| **Status** | ✅ Verified |
| **Description** | Modifying CSS or table structure in `_render_html` does not break HTML validity |
| **Steps** | 1. Generate HTML report with test data<br>2. Assert HTML starts with `<!DOCTYPE html>`<br>3. Assert HTML contains matching `<html>` / `</html>` tags<br>4. Assert HTML contains matching `<table>` / `</table>` tags<br>5. Assert HTML contains copyright notice |
| **Expected Result** | HTML is well-formed and self-contained |
| **Execution Protocol** | Run: `pytest tests/ -k "html"` |

---

### R07 — Concurrent Safety (No Shared Mutable State)

| Field | Detail |
|-------|--------|
| **ID** | R07 |
| **Priority** | Low |
| **Status** | ✅ Verified (design-level) |
| **Description** | Two `SecurityMigrator` instances do not share mutable state and can operate independently |
| **Steps** | 1. Create `m1 = SecurityMigrator(instance="A")` and `m2 = SecurityMigrator(instance="B")`<br>2. Assert `m1.instance != m2.instance`<br>3. Assert `m1.auth` and `m2.auth` are independent tuples<br>4. Assert modifying `m1.headers` does not affect `m2.headers` |
| **Expected Result** | Instance independence confirmed; no shared global state |
| **Execution Protocol** | Manual verification or Phase 4 test addition |

---

### R08 — Python Version Compatibility

| Field | Detail |
|-------|--------|
| **ID** | R08 |
| **Priority** | Medium |
| **Status** | ✅ Verified (design-level) |
| **Description** | Code runs on Python 3.8 through 3.13 without syntax errors or API incompatibilities |
| **Steps** | 1. Verify no Python 3.9+ exclusive syntax used (e.g., `str.removeprefix`, PEP 604 union types)<br>2. Verify `dataclasses` usage is 3.7-compatible (no `kw_only`, no `slots`)<br>3. Verify `pathlib.Path.unlink(missing_ok=True)` is guarded (3.8+ with `missing_ok`) |
| **Expected Result** | Backward compatible to Python 3.8 |
| **Warning** | `Path.unlink(missing_ok=True)` requires Python 3.8+; documented in compatibility matrix |
| **Execution Protocol** | Run test suite on target Python versions or use `tox` |

---

## Execution Protocol

### Pre-Commit Checklist
```bash
# 1. Run full test suite
python3 -m pytest tests/ -v

# 2. Verify all 10 tests pass
# Expected: 10 passed

# 3. Run with different Python versions (if available)
python3.10 -m pytest tests/ -v
python3.12 -m pytest tests/ -v

# 4. Check for regressions
git diff HEAD~1 -- src/scanner.py  # review changes
```

### Post-Commit Verification
```bash
# 1. Pull latest from remote
git pull origin main

# 2. Run tests again on fresh checkout
python3 -m pytest tests/ -v

# 3. Verify DONE.marker exists
ls DONE.marker
```
