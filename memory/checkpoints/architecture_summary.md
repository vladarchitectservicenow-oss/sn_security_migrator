# sn_security_migrator — Architecture Summary

**Product:** sn_security_migrator  
**Scope:** `x_sn_security_migrator`  
**Version:** 1.0.0 (Zurich)  
**Author:** Vladimir Kapustin  
**License:** AGPL-3.0  
**Last Updated:** 2026-06-02

---

## 1. Component Table

| Component | Layer | Language | Responsibility | Dependencies |
|-----------|-------|----------|---------------|--------------|
| `scanner.py` | Acquisition | Python 3.10+ | REST-based ServiceNow table scanning, failure classification, report generation | `requests` |
| `SecurityMigrator` (class) | Core | Python | Orchestration: list failed jobs, classify failures, generate fix scripts, render reports | `scanner.py` dataclasses |
| `FailedJob` (dataclass) | Model | Python | Immutable record of a failed migration job (sys_id, name, state, error_message, failure_type, fix_script) | — |
| `SecurityReport` (dataclass) | Model | Python | Aggregate report container (instance, timestamp, total_jobs, failed_jobs, jobs[]) | `FailedJob` |
| `FAILURE_TYPES` (dict) | Classification | Python Regex | Regex patterns for classifying failure types: password, encryption, acl, snc_identity, mid_server, unknown | `re` stdlib |
| ServiceNow REST API | External | HTTP/JSON | `sys_schedule_entry` table via Table API (`/api/now/table/sys_schedule_entry`) | ServiceNow Instance |
| `test_security_migrator.py` | Test | Python | 10 unit tests covering classification, fix scripts, mocked runs, HTML rendering, save/read | `unittest`, `scanner` |
| HTML Report Renderer | Presentation | Python | Inline HTML template with CSS styling for human-readable failed-job report | `SecurityReport` |

---

## 2. ASCII Data Flow Diagram

```
 ┌─────────────────────────────────────────────────────────────────────┐
 │                     SN SECURITY MIGRATOR                            │
 │                                                                     │
 │  ┌──────────┐     ┌──────────────────┐     ┌──────────────────┐    │
 │  │ ServiceNow│────▶│ SecurityMigrator │────▶│  classify_failure│    │
 │  │ Instance  │     │  .run()          │     │  (regex patterns) │    │
 │  │ (REST API)│     │                  │     │                  │    │
 │  └──────────┘     └──────┬───────────┘     └────────┬─────────┘    │
 │                          │                          │               │
 │                          ▼                          ▼               │
 │                 ┌────────────────┐     ┌──────────────────────┐    │
 │                 │ FailedJob[]    │     │ generate_fix_script()│    │
 │                 │ (dataclass)    │     │ (per failure type)   │    │
 │                 └───────┬────────┘     └──────────┬───────────┘    │
 │                         │                         │                │
 │                         └─────────┬───────────────┘                │
 │                                   ▼                                │
 │                          ┌─────────────────┐                       │
 │                          │ SecurityReport  │                       │
 │                          │ (dataclass)     │                       │
 │                          └────────┬────────┘                       │
 │                                   │                                │
 │                     ┌─────────────┼─────────────┐                  │
 │                     ▼             ▼             ▼                  │
 │              ┌──────────┐  ┌───────────┐  ┌──────────┐            │
 │              │ JSON File│  │ HTML File │  │ stdout   │            │
 │              │ (reports/)│  │ (reports/)│  │ (console)│            │
 │              └──────────┘  └───────────┘  └──────────┘            │
 └─────────────────────────────────────────────────────────────────────┘
```

---

## 3. API Contract

### Internal Class: `SecurityMigrator`

| Method | Parameters | Returns | Side Effects | Description |
|--------|-----------|---------|--------------|-------------|
| `__init__` | `instance: str`, `user: str`, `password: str` | — | Sets `self.auth`, `self.headers` | Initialize with ServiceNow credentials |
| `_get` | `endpoint: str`, `params: Optional[dict]` | `List[dict]` | HTTP GET request | Internal REST call wrapper; raises `RuntimeError` on non-200 |
| `list_schedule_entries` | `limit: int = 500` | `List[dict]` | GET sys_schedule_entry | Query ServiceNow for failed security migration jobs |
| `classify_failure` | `error_message: str` | `str` (failure_type) | — | Regex classification: password \| encryption \| acl \| snc_identity \| mid_server \| unknown |
| `generate_fix_script` | `ftype: str`, `job_name: str` | `str` | — | Generates JavaScript fix script template per failure type |
| `run` | `limit: int = 500` | `SecurityReport` | HTTP calls | Orchestrates full scan → classify → generate pipeline |
| `save_report` | `report: SecurityReport`, `out_dir: str = "reports"` | `Path` | Writes JSON + HTML files | Persists report to disk |
| `_render_html` (static) | `report: SecurityReport` | `str` | — | Renders HTML template with inline CSS |

### External: ServiceNow Table API

```
GET /api/now/table/sys_schedule_entry
  ?sysparm_limit={limit}
  &sysparm_fields=sys_id,name,state,error_message,sys_created_on
  &sysparm_query=nameLIKEsecurity^state=failure
```

Response: `{"result": [{sys_id, name, state, error_message, sys_created_on}, ...]}`

---

## 4. Performance Characteristics

| Metric | Expected Value | Notes |
|--------|---------------|-------|
| Scan time (500 jobs) | < 30 seconds | Dependent on instance latency |
| Classification speed | < 1 ms per job | Regex-based, in-memory |
| Report generation | < 500 ms | JSON serialization + HTML string building |
| Memory footprint | < 50 MB | Minimal — no large in-memory caches |
| Network calls per run | 1 (single GET) | Single table API call with query filter |
| Concurrent safety | Not thread-safe | Sequential execution model; no shared mutable state |

---

## 5. Security Model

| Concern | Implementation |
|---------|---------------|
| Authentication | HTTP Basic Auth (`requests` library with `auth=(user, password)` tuple) |
| Transport | HTTPS enforced via instance URL scheme |
| Credential storage | Environment variable `SN_PASSWORD` (never hardcoded in source beyond default fallback) |
| Data at rest | Reports written to local filesystem; no encryption at rest (consumer responsibility) |
| PII handling | No PII stored in reports; error messages may contain table/field names only |
| Input validation | ServiceNow API returns structured JSON; no SQL injection risk |
| Least privilege | Service account should have `snc_read_only` role; no write operations performed |

---

## 6. Compatibility Matrix

| Component | Min Version | Recommended | Notes |
|-----------|------------|-------------|-------|
| Python | 3.8 | 3.12+ | Uses dataclasses (3.7+), f-strings (3.6+) |
| `requests` library | 2.25.0 | 2.32.0+ | Standard HTTP library |
| ServiceNow Instance | San Diego | Zurich (Xanadu+) | Table API stable across releases |
| OS | Linux, macOS, Windows | Linux | Path handling uses `pathlib` (cross-platform) |
| pytest | 7.0 | 8.0+ | Test framework (dev dependency) |
| unittest | stdlib | stdlib | Built-in Python testing (zero external dep) |
