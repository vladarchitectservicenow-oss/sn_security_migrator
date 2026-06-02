# Test Suite SOP — sn_security_migrator

**Product:** sn_security_migrator  
**Scope:** `x_sn_security_migrator`  
**Author:** Vladimir Kapustin  
**License:** AGPL-3.0  
**Version:** 1.0.0 (Zurich)  
**Last Updated:** 2026-06-02

---

## Overview

This SOP defines the complete test suite for the SN Security Migrator. It covers unit-level validation of failure classification, fix script generation, report rendering, mocked API integration, and edge-case handling. All tests are implemented in `tests/test_security_migrator.py` using Python's `unittest` framework.

**Test Framework:** `unittest` (stdlib) + `pytest` runner  
**Test Location:** `tests/test_security_migrator.py`  
**Execution Command:** `python3 -m pytest tests/ -v`  
**Expected Result:** 10/10 PASS

---

## Test Scenarios (T01–T12)

### T01 — Password Failure Classification

| Field | Detail |
|-------|--------|
| **ID** | T01 |
| **Priority** | P0 |
| **Category** | Core — Classification Engine |
| **Description** | Verify the `classify_failure` method correctly identifies password-related migration failures from error message text |
| **Preconditions** | `SecurityMigrator` instance initialized; `FAILURE_TYPES` dictionary loaded |
| **Steps** | 1. Pass error message `"password migration failed"` to `classify_failure()`<br>2. Pass error message `"credential update error"` to `classify_failure()`<br>3. Pass error message `"pwd sync incomplete"` to `classify_failure()` |
| **Expected Results** | All three return `"password"` |
| **Implementation** | `test_password_classification` in `tests/test_security_migrator.py` |
| **Status** | ✅ PASS |

### T02 — Encryption Failure Classification

| Field | Detail |
|-------|--------|
| **ID** | T02 |
| **Priority** | P0 |
| **Category** | Core — Classification Engine |
| **Description** | Verify encryption-related failures are identified by keywords: encrypt, key, certificate, ssl, tls |
| **Preconditions** | `SecurityMigrator` instance initialized |
| **Steps** | 1. Pass `"encryption key mismatch"` to `classify_failure()`<br>2. Pass `"certificate expired"` to `classify_failure()`<br>3. Pass `"TLS handshake failure"` to `classify_failure()` |
| **Expected Results** | All three return `"encryption"` |
| **Implementation** | `test_encryption_classification` in `tests/test_security_migrator.py` |
| **Status** | ✅ PASS |

### T03 — ACL Failure Classification

| Field | Detail |
|-------|--------|
| **ID** | T03 |
| **Priority** | P0 |
| **Category** | Core — Classification Engine |
| **Description** | Verify ACL-related failures are identified by keywords: acl, access control, security rule |
| **Preconditions** | `SecurityMigrator` instance initialized |
| **Steps** | 1. Pass `"ACL restriction invalid"` to `classify_failure()`<br>2. Pass `"access control rule denied"` to `classify_failure()` |
| **Expected Results** | Both return `"acl"` |
| **Implementation** | `test_acl_classification` in `tests/test_security_migrator.py` |
| **Status** | ✅ PASS |

### T04 — Unknown Failure Classification

| Field | Detail |
|-------|--------|
| **ID** | T04 |
| **Priority** | P0 |
| **Category** | Core — Classification Engine |
| **Description** | Verify that error messages not matching any known pattern are classified as `"unknown"` |
| **Preconditions** | `SecurityMigrator` instance initialized |
| **Steps** | 1. Pass `"random error"` to `classify_failure()`<br>2. Pass `""` (empty string) to `classify_failure()` |
| **Expected Results** | Both return `"unknown"` |
| **Implementation** | `test_unknown_classification` in `tests/test_security_migrator.py` |
| **Status** | ✅ PASS |

### T05 — SNC Identity Failure Classification

| Field | Detail |
|-------|--------|
| **ID** | T05 |
| **Priority** | P0 |
| **Category** | Core — Classification Engine |
| **Description** | Verify `snc_identity` classification catches instance identity migration errors |
| **Preconditions** | `SecurityMigrator` instance initialized |
| **Steps** | 1. Pass `"SNC identity mismatch"` to `classify_failure()`<br>2. Pass `"instance ID migration error"` to `classify_failure()`<br>3. Pass `"sys_id migration failure"` to `classify_failure()` |
| **Expected Results** | All three return `"snc_identity"` |
| **Implementation** | `test_snc_identity_classification` (to be added) |
| **Status** | ⬜ TODO — Add to test suite in Phase 4 |

### T06 — Fix Script: Password Migration

| Field | Detail |
|-------|--------|
| **ID** | T06 |
| **Priority** | P1 |
| **Category** | Fix Script Generation |
| **Description** | Verify `generate_fix_script` produces a JavaScript snippet with password migration instructions |
| **Preconditions** | `SecurityMigrator` instance initialized |
| **Steps** | 1. Call `generate_fix_script("password", "Test Job")`<br>2. Assert script contains `"Migrating password"`<br>3. Assert script contains `"// Fix script for Test Job"` |
| **Expected Results** | Script string is non-empty and contains expected substrings |
| **Implementation** | `test_fix_script_password` in `tests/test_security_migrator.py` |
| **Status** | ✅ PASS |

### T07 — Fix Script: Encryption Sync

| Field | Detail |
|-------|--------|
| **ID** | T07 |
| **Priority** | P1 |
| **Category** | Fix Script Generation |
| **Description** | Verify encryption fix script references Encryption Key Management module |
| **Preconditions** | `SecurityMigrator` instance initialized |
| **Steps** | 1. Call `generate_fix_script("encryption", "Encryption Job")`<br>2. Assert script contains `"Syncing encryption keys"` |
| **Expected Results** | Script directs user to Encryption Key Management |
| **Implementation** | `test_fix_script_encryption` (to be added) |
| **Status** | ⬜ TODO — Add to test suite in Phase 4 |

### T08 — Fix Script: Unknown Type Falls Back

| Field | Detail |
|-------|--------|
| **ID** | T08 |
| **Priority** | P1 |
| **Category** | Fix Script Generation |
| **Description** | Verify that an unrecognized failure type receives a generic "Manual review required" fallback script |
| **Preconditions** | `SecurityMigrator` instance initialized |
| **Steps** | 1. Call `generate_fix_script("nonexistent", "Test Job")`<br>2. Assert script contains `"Manual review required"` |
| **Expected Results** | Fallback script returned; no KeyError raised |
| **Implementation** | `test_fix_script_empty` in `tests/test_security_migrator.py` |
| **Status** | ✅ PASS |

### T09 — Mocked Full Pipeline Run

| Field | Detail |
|-------|--------|
| **ID** | T09 |
| **Priority** | P2 |
| **Category** | Integration — Mocked |
| **Description** | Verify end-to-end pipeline (scan → classify → generate → report) using mocked API data |
| **Preconditions** | `SecurityMigrator._get` is monkey-patched with mock data returning 2 jobs (password + encryption) |
| **Steps** | 1. Replace `_get` with lambda returning mock data<br>2. Call `run()`<br>3. Assert `report.total_jobs == 2`<br>4. Assert `report.jobs[0].failure_type == "password"`<br>5. Assert `report.jobs[1].failure_type == "encryption"` |
| **Expected Results** | Report contains 2 classified jobs with fix scripts |
| **Implementation** | `test_mocked_run` in `tests/test_security_migrator.py` |
| **Status** | ✅ PASS |

### T10 — Empty Data Handling

| Field | Detail |
|-------|--------|
| **ID** | T10 |
| **Priority** | P2 |
| **Category** | Edge Case — Empty Results |
| **Description** | Verify scanner handles zero failed jobs gracefully without crashing |
| **Preconditions** | `SecurityMigrator._get` monkey-patched to return `[]` |
| **Steps** | 1. Replace `_get` with lambda returning empty list<br>2. Call `run()`<br>3. Assert `report.total_jobs == 0`<br>4. Assert `len(report.jobs) == 0` |
| **Expected Results** | Report generated with zero jobs; no exceptions |
| **Implementation** | `test_empty_run` in `tests/test_security_migrator.py` |
| **Status** | ✅ PASS |

### T11 — HTML Report Rendering

| Field | Detail |
|-------|--------|
| **ID** | T11 |
| **Priority** | P2 |
| **Category** | Presentation |
| **Description** | Verify HTML report contains expected structure with embedded job data |
| **Preconditions** | A `SecurityReport` object created with 1 failed job |
| **Steps** | 1. Create `SecurityReport` with test data<br>2. Call `_render_html(report)`<br>3. Assert HTML contains `"Security Migrator"`<br>4. Assert HTML contains `"Test"` (job name)<br>5. Assert HTML has `<!DOCTYPE html>` and `</html>` tags |
| **Expected Results** | Valid HTML string with embedded job details |
| **Implementation** | `test_html_render` in `tests/test_security_migrator.py` |
| **Status** | ✅ PASS |

### T12 — Report Save and Read

| Field | Detail |
|-------|--------|
| **ID** | T12 |
| **Priority** | P2 |
| **Category** | Persistence |
| **Description** | Verify `save_report` writes JSON and HTML files to disk and they exist |
| **Preconditions** | Test `SecurityReport` with 0 jobs |
| **Steps** | 1. Call `save_report(report)`<br>2. Assert returned `Path` exists<br>3. Assert JSON file exists (same stem, `.json` suffix)<br>4. Clean up both files |
| **Expected Results** | Both JSON and HTML files written and readable |
| **Implementation** | `test_save_and_read` in `tests/test_security_migrator.py` |
| **Status** | ✅ PASS |

---

## Priority Distribution

| Priority | Count | Test IDs | Rationale |
|----------|-------|----------|-----------|
| **P0** | 5 | T01, T02, T03, T04, T05 | Core classification engine — breaks all downstream functionality if wrong |
| **P1** | 3 | T06, T07, T08 | Fix script generation — critical for user-facing output but classification is prerequisite |
| **P2** | 4 | T09, T10, T11, T12 | End-to-end, edge cases, rendering, persistence — important but non-blocking for MVP |

---

## ASCII Coverage Map

```
                  Classification Engine
                  ┌─────────────────────┐
                  │ T01 password    ✅  │
                  │ T02 encryption  ✅  │
                  │ T03 acl         ✅  │
                  │ T04 unknown     ✅  │
                  │ T05 snc_identity ⬜ │
                  └────────┬────────────┘
                           │
                  ┌────────▼────────────┐
                  │  Fix Script Gen      │
                  │ T06 password    ✅   │
                  │ T07 encryption  ⬜   │
                  │ T08 unknown     ✅   │
                  └────────┬────────────┘
                           │
                  ┌────────▼────────────┐
                  │  Integration         │
                  │ T09 mocked run  ✅   │
                  │ T10 empty data  ✅   │
                  └────────┬────────────┘
                           │
                  ┌────────▼────────────┐
                  │  Presentation        │
                  │ T11 HTML render ✅   │
                  │ T12 save+read   ✅   │
                  └─────────────────────┘

    ✅ = Implemented & Passing    ⬜ = Planned (Phase 4)
```

---

## Execution Protocol

### Prerequisites
```bash
# Ensure Python 3.10+ is available
python3 --version

# Install test dependencies (if using pytest for better output)
pip install pytest
```

### Run All Tests
```bash
cd sn_security_migrator
python3 -m pytest tests/ -v
# OR
python3 -m unittest discover -s tests -v
```

### Run Specific Test Class
```bash
python3 -m pytest tests/test_security_migrator.py::TestSecurityMigrator -v
```

### Run Single Test
```bash
python3 -m pytest tests/test_security_migrator.py::TestSecurityMigrator::test_password_classification -v
```

### Expected Output
```
tests/test_security_migrator.py::TestSecurityMigrator::test_password_classification PASSED
tests/test_security_migrator.py::TestSecurityMigrator::test_encryption_classification PASSED
tests/test_security_migrator.py::TestSecurityMigrator::test_acl_classification PASSED
tests/test_security_migrator.py::TestSecurityMigrator::test_unknown_classification PASSED
tests/test_security_migrator.py::TestSecurityMigrator::test_fix_script_password PASSED
tests/test_security_migrator.py::TestSecurityMigrator::test_fix_script_empty PASSED
tests/test_security_migrator.py::TestSecurityMigrator::test_mocked_run PASSED
tests/test_security_migrator.py::TestSecurityMigrator::test_empty_run PASSED
tests/test_security_migrator.py::TestSecurityMigrator::test_html_render PASSED
tests/test_security_migrator.py::TestSecurityMigrator::test_save_and_read PASSED

============================== 10 passed in 0.05s ==============================
```

---

## Regression Prevention

After any code change to `src/scanner.py`, run the full suite. Any test failure indicates a regression. Key areas to watch:

1. **Adding new regex patterns:** May change classification for existing error messages — run T01–T05
2. **Modifying fix script templates:** Run T06–T08
3. **Changing API call logic:** Run T09–T10
4. **Updating HTML template:** Run T11
5. **Changing file output path:** Run T12
