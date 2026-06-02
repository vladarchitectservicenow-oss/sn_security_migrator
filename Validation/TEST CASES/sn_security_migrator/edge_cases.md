# Edge Cases — sn_security_migrator

**Product:** sn_security_migrator  
**Scope:** `x_sn_security_migrator`  
**Author:** Vladimir Kapustin  
**License:** AGPL-3.0  
**Last Updated:** 2026-06-02

---

## Overview

Edge cases test boundary conditions, error states, and unusual inputs that the scanner may encounter in production. These complement the core test suite (T01–T12) and regression cases (R01–R08).

---

## Edge Cases (E01–E08)

### E01 — Empty Table (Zero Records)

| Field | Detail |
|-------|--------|
| **ID** | E01 |
| **Priority** | P0 |
| **Coverage Status** | ✅ Covered by T10 |
| **Description** | ServiceNow returns an empty `result` array — no failed migration jobs exist |
| **Expected Behavior** | `run()` returns `SecurityReport` with `total_jobs=0`, `failed_jobs=0`, `jobs=[]` |
| **Actual Behavior** | ✅ Correct — returns empty report; no crash, no division by zero |
| **Risk** | Low — handled cleanly in mock test |
| **Production Concern** | Empty result may indicate ACL restriction rather than absence of jobs; log warning when 0 results returned |

---

### E02 — Large Result Set (500+ Jobs)

| Field | Detail |
|-------|--------|
| **ID** | E02 |
| **Priority** | P1 |
| **Coverage Status** | ⬜ Not covered — requires integration test |
| **Description** | ServiceNow returns 500+ failed jobs (the `sysparm_limit` default). Results may be truncated. |
| **Expected Behavior** | Scanner should detect when `len(result) == limit` and log warning: "Result set may be truncated — consider pagination" |
| **Actual Behavior** | ⚠️ Currently silently returns exactly 500 jobs with no truncation warning. User assumes complete scan. |
| **Risk** | Medium — data completeness issue |
| **Mitigation** | Implement pagination check: if `len(result) == limit`, log warning and suggest `--limit` increase |

---

### E03 — Null/Missing Fields in API Response

| Field | Detail |
|-------|--------|
| **ID** | E03 |
| **Priority** | P1 |
| **Coverage Status** | ✅ Partially covered — code uses `.get()` with defaults |
| **Description** | ServiceNow API returns a job entry with missing fields (`error_message` is None or absent, `name` missing) |
| **Expected Behavior** | Scanner uses `dict.get(key, "")` defaults and does not crash |
| **Actual Behavior** | ✅ Code uses `.get("error_message", "")`, `.get("sys_id", "")`, `.get("name", "")`, `.get("state", "")` — safe defaults |
| **Risk** | Low — defensive coding already in place |
| **Gap** | Empty `error_message` classifies as "unknown" via regex not matching `""` — expected behavior |

---

### E04 — Special Characters in Job Names

| Field | Detail |
|-------|--------|
| **ID** | E04 |
| **Priority** | P2 |
| **Coverage Status** | ⬜ Not covered |
| **Description** | Job name contains special characters: Unicode (emoji, CJK), HTML entities (`&`, `<`, `>`), SQL-like injection strings |
| **Expected Behavior** | Scanner handles Unicode in job names without crashing; HTML report escapes special characters |
| **Actual Behavior** | ⚠️ `_render_html` uses raw string interpolation — job names like `<script>alert(1)</script>` would be injected as-is into HTML |
| **Risk** | Medium — XSS vulnerability if attacker can create malicious job names in ServiceNow |
| **Mitigation** | HTML-escape all dynamic content: `import html; html.escape(j.name)` in `_render_html` (Risk R11) |

---

### E05 — API Timeout

| Field | Detail |
|-------|--------|
| **ID** | E05 |
| **Priority** | P1 |
| **Coverage Status** | ⬜ Not covered — requires network simulation |
| **Description** | ServiceNow instance is slow or unreachable; `requests.get` hangs for 30 seconds or raises `requests.Timeout` |
| **Expected Behavior** | Scanner surfaces clear error message: "Connection to {instance} timed out after {timeout}s. Check network/VPN." |
| **Actual Behavior** | ⚠️ `requests.get` has `timeout=30` hardcoded. If timeout occurs, `requests.exceptions.Timeout` propagates as unhandled exception. |
| **Risk** | Medium — unhandled exception with confusing stack trace |
| **Mitigation** | Catch `requests.Timeout` and `requests.ConnectionError` in `_get`; re-raise as `RuntimeError` with user-friendly message |

---

### E06 — Concurrent Scan Invocations

| Field | Detail |
|-------|--------|
| **ID** | E06 |
| **Priority** | P2 |
| **Coverage Status** | ⬜ Not covered — design-level only |
| **Description** | Two scanner instances run simultaneously, both calling `save_report()` to the same `reports/` directory |
| **Expected Behavior** | Each instance writes to uniquely-named files; no file corruption from interleaved writes |
| **Actual Behavior** | ⚠️ File names include timestamp truncated to date (`report.timestamp[:10]`), so two runs on the same day to the same instance produce identical filenames → second run overwrites first |
| **Risk** | Low-Medium — historical report data lost; no corruption but data loss |
| **Mitigation** | Include full timestamp or PID in filename: `security_migrator_{timestamp}_{pid}_{host}.html` |

---

### E07 — Malformed JSON Response from ServiceNow

| Field | Detail |
|-------|--------|
| **ID** | E07 |
| **Priority** | P2 |
| **Coverage Status** | ⬜ Not covered |
| **Description** | ServiceNow returns HTTP 200 but response body is not valid JSON (e.g., HTML error page, empty body) |
| **Expected Behavior** | Scanner catches `json.JSONDecodeError` and surfaces meaningful error |
| **Actual Behavior** | ⚠️ `r.json()` in `_get` will raise `requests.exceptions.JSONDecodeError` unhandled |
| **Risk** | Low-Medium — rare scenario but unhandled when it occurs |
| **Mitigation** | Wrap `r.json()` in try/except; raise `RuntimeError` with status code and raw response prefix |

---

### E08 — Empty or Whitespace-Only Error Messages

| Field | Detail |
|-------|--------|
| **ID** | E08 |
| **Priority** | P2 |
| **Coverage Status** | ✅ Partially covered |
| **Description** | `error_message` field is empty string `""` or whitespace-only `"   "` |
| **Expected Behavior** | Classification returns `"unknown"`; fix script generates "Manual review required" |
| **Actual Behavior** | ✅ Regex does not match empty/whitespace strings → `"unknown"`. Fix script generation works correctly. |
| **Risk** | Low — correctly handled |
| **Gap** | Whitespace-only messages might match regex if pattern is loose; review patterns for anchor boundaries |

---

## Priority Distribution

| Priority | Count | Case IDs |
|----------|-------|----------|
| **P0** | 1 | E01 (empty data — core robustness) |
| **P1** | 3 | E02 (truncation), E03 (null fields), E05 (timeout) |
| **P2** | 4 | E04 (special chars/XSS), E06 (concurrency), E07 (malformed JSON), E08 (whitespace) |

---

## Coverage Status Summary

| Status | Count | Cases |
|--------|-------|-------|
| ✅ Covered (existing tests) | 3 | E01, E03, E08 |
| ⚠️ Partially covered / design-level | 2 | E04, E06 |
| ⬜ Not covered | 3 | E02, E05, E07 |

**Coverage Ratio:** 3/8 fully covered (37.5%) — targeted for improvement in Phase 4

---

## Execution Protocol for Edge Cases

```bash
# Run existing coverage (covered cases)
python3 -m pytest tests/ -v -k "empty or classification"

# Manual edge case validation (for uncovered cases)
# E02: Set sysparm_limit=1 and verify truncation awareness
# E04: Add test with special chars: <script>, emoji, CJK
# E05: Simulate with requests_mock or responses library
# E07: Mock response with invalid JSON body
```
