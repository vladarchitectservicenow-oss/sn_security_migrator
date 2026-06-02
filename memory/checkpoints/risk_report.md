# sn_security_migrator — Risk Report

**Product:** sn_security_migrator  
**Scope:** `x_sn_security_migrator`  
**Author:** Vladimir Kapustin  
**License:** AGPL-3.0  
**Last Updated:** 2026-06-02

---

## Risk Register (12 Risks)

### Critical (P0)

| ID | Risk | Severity | Likelihood | Impact | Status | Mitigation |
|----|------|----------|------------|--------|--------|------------|
| **R01** | ServiceNow instance unreachable (network outage, VPN failure, instance down) | P0 | Medium | Critical — Scanner returns 0 results silently or crashes | 🟡 Open | Implement retry with exponential backoff (3 attempts); add connectivity pre-check before scan; set `--timeout` parameter with reasonable default (30s) |
| **R02** | Authentication failure (expired credentials, password rotation, IP whitelist change) | P0 | Medium | Critical — All API calls fail with 401; no data collected | 🟡 Open | Validate credentials on startup; surface clear error message with remediation steps; support OAuth token in future release |
| **R03** | Missing `sys_schedule_entry` table access due to ACL restrictions | P0 | Low | Critical — RuntimeError on first API call; scanner unusable | 🟢 Mitigated | Document required `snc_read_only` role; add table accessibility check in `__init__` |
| **R04** | ServiceNow API version deprecation (Table API v1 removed) | P0 | Very Low | Critical — All REST calls fail | 🟢 Mitigated | Table API is ServiceNow's most stable interface; no deprecation announced; monitor ServiceNow release notes quarterly |

### High (P1)

| ID | Risk | Severity | Likelihood | Impact | Status | Mitigation |
|----|------|----------|------------|--------|--------|------------|
| **R05** | `requests` library vulnerability (CVE in dependency) | P1 | Low | High — Potential for MITM or data exfiltration if running on compromised network | 🟡 Open | Pin `requests` to latest stable; run `pip-audit` in CI; use HTTPS exclusively; add `requirements.txt` |
| **R06** | Large result set (>500 failed jobs) causing memory pressure or timeout | P1 | Medium | High — Scanner OOM or timeout; incomplete results | 🟡 Open | Implement pagination (`sysparm_offset`); add `--limit` CLI flag with default 500; log warning when result count equals limit (possible truncation) |
| **R07** | Concurrent scanner instances writing conflicting report files | P1 | Low | High — Race condition on `reports/` directory; corrupted or overwritten files | 🟡 Open | Include PID or UUID in report filenames; add file locking (`fcntl`); document sequential execution model |
| **R08** | Incomplete failure classification (new error patterns not matching any regex) | P1 | Medium | Medium — Jobs classified as "unknown"; generic fix scripts may not apply | 🟡 Open | Log all unmatched error messages for review; add feedback loop to update `FAILURE_TYPES` patterns; maintain pattern library as separate config file |

### Medium (P2)

| ID | Risk | Severity | Likelihood | Impact | Status | Mitigation |
|----|------|----------|------------|--------|--------|------------|
| **R09** | Report directory disk space exhaustion (many large reports accumulated) | P2 | Low | Medium — Disk full; write failures | 🟢 Mitigated | Reports are small (<100KB each); user manages cleanup; document retention policy |
| **R10** | Default credentials (`admin`/hardcoded password) exposed in source code | P2 | Medium | Medium — Security vulnerability if repo is public and default instance accessible | 🟡 Open | Remove hardcoded default password; require `SN_PASSWORD` env var; add `.env.example` without real values; add pre-commit hook to scan for secrets |
| **R11** | HTML report XSS vulnerability (error messages containing `<script>` tags) | P2 | Very Low | Medium — If attacker can inject script into ServiceNow error_message field | 🟡 Open | HTML-escape all dynamic content in `_render_html`; use `html.escape()` from stdlib |
| **R12** | Test suite runs against production instance and modifies data | P2 | Low | High — Accidental data modification in production | 🟢 Mitigated | Tests use mocked `_get` method; no real API calls in unit tests; integration tests require separate dev instance |

---

## Risk Trend Chart (ASCII)

```
Risk Severity Distribution:
  P0 ████  (4 risks)
  P1 ████  (4 risks)
  P2 ████  (4 risks)

Status Distribution:
  🟢 Mitigated   ████████  (5 risks: R03, R04, R09, R12, ...)
  🟡 Open         ████████████  (7 risks: R01, R02, R05, R06, R07, R08, R10, R11)

Risk Reduction Trend (Q2→Q4 2026):
  Q2: 7 open, 5 mitigated  ████████████░░░░░░░░
  Q3: 4 open, 8 mitigated  ████████░░░░░░░░░░░░ (target)
  Q4: 2 open, 10 mitigated ████░░░░░░░░░░░░░░░░ (target)
```

---

## Quarterly Mitigation Roadmap

### Q3 2026 (Jul–Sep)

| Action Item | Risks Addressed | Effort | Owner | Deliverable |
|------------|----------------|--------|-------|-------------|
| Add retry logic with exponential backoff | R01 | 2h | Dev | `scanner.py` update with `urllib3.Retry` |
| Implement `requirements.txt` with pinned versions | R05 | 0.5h | Dev | `requirements.txt` |
| Add `--limit` CLI flag and pagination | R06 | 3h | Dev | Updated `list_schedule_entries` with offset support |
| Remove hardcoded password; add `.env.example` | R10 | 1h | Dev | Clean `scanner.py`, new `.env.example` |
| HTML-escape all dynamic content in reports | R11 | 1h | Dev | `html.escape()` in `_render_html` |
| Add PID to report filenames | R07 | 1h | Dev | `save_report` with `os.getpid()` suffix |
| Log unmatched error messages for review | R08 | 2h | Dev | `classify_failure` logging enhancement |
| Implement credential validation on startup | R02 | 2h | Dev | `__init__` validation call |

### Q4 2026 (Oct–Dec)

| Action Item | Risks Addressed | Effort | Owner | Deliverable |
|------------|----------------|--------|-------|-------------|
| Add `pip-audit` to CI pipeline | R05 | 1h | DevOps | GitHub Actions workflow |
| Externalize failure patterns to config file | R08 | 3h | Dev | `failure_patterns.yaml` |
| Add pre-commit hook for secret scanning | R10 | 1h | DevOps | `.pre-commit-config.yaml` |
| Document report retention policy | R09 | 0.5h | Docs | README section |
