# sn_security_migrator — Dependency Report

**Product:** sn_security_migrator  
**Scope:** `x_sn_security_migrator`  
**Author:** Vladimir Kapustin  
**License:** AGPL-3.0  
**Last Updated:** 2026-06-02

---

## 1. ServiceNow Platform Dependencies

### Required Plugins

| Plugin ID | Plugin Name | Version Min | Purpose | Criticality |
|-----------|------------|-------------|---------|-------------|
| `com.glide.rest.api` | REST API Plugin | Washington | Enables Table API endpoint access | **P0** (without this, scanner cannot connect) |
| `com.snc.schedule_management` | Schedule Management | San Diego | Provides `sys_schedule_entry` table for failed job tracking | P1 |

### Required Tables

| Table | Access Level | Purpose | Notes |
|-------|-------------|---------|-------|
| `sys_schedule_entry` | Read | Source of failed security migration jobs | Queried via REST Table API |
| `sys_properties` | Read (optional) | Instance configuration verification | Not directly used by scanner but relevant for diagnostics |

### Required Roles

| Role | Access Needed | Purpose |
|------|--------------|---------|
| `snc_read_only` | Table read access | Minimum privilege for scanning |
| `admin` (default) | Full access | Used in default configuration; should be restricted in production |

---

## 2. Python Dependencies

### Runtime Dependencies

| Package | Version | Purpose | License | Install |
|---------|---------|---------|---------|---------|
| `requests` | >=2.25.0, <3.0 | HTTP client for ServiceNow REST API | Apache 2.0 | `pip install requests` |

### Standard Library (Runtime — No Install Required)

| Module | Purpose |
|--------|---------|
| `json` | JSON serialization/deserialization for API responses and report output |
| `os` | Environment variable access (`SN_PASSWORD`) |
| `re` | Regular expressions for failure type classification |
| `dataclasses` | Immutable data structures (`FailedJob`, `SecurityReport`) |
| `datetime` / `timezone` | UTC timestamps for reports |
| `pathlib` | Cross-platform file path handling for report output |

### Test Dependencies

| Package | Version | Purpose | License |
|---------|---------|---------|---------|
| `pytest` | >=7.0 | Test runner with verbose output | MIT |
| `unittest` | stdlib | Test framework (Python built-in) | PSF |

---

## 3. Version Compatibility Matrix

| Python Version | `requests` Compat | `pytest` Compat | Status |
|---------------|------------------|----------------|--------|
| 3.8 | 2.25.0–2.32.x | 7.0–8.x | Supported (EOL) |
| 3.9 | 2.25.0–2.32.x | 7.0–8.x | Supported |
| 3.10 | 2.28.0–2.32.x | 7.2–8.x | **Recommended** |
| 3.11 | 2.28.0–2.32.x | 7.2–8.x | Supported |
| 3.12 | 2.31.0–2.32.x | 7.4–8.x | **Recommended** |
| 3.13 | 2.32.x | 8.x | Supported (requires testing) |

---

## 4. ServiceNow Release Compatibility

| Release | Release Date | Table API | Status |
|---------|-------------|-----------|--------|
| San Diego | 2022-03 | Stable | Supported |
| Tokyo | 2022-09 | Stable | Supported |
| Utah | 2023-03 | Stable | Supported |
| Vancouver | 2023-09 | Stable | Supported |
| Washington DC | 2024-03 | Stable | Supported |
| Xanadu | 2024-09 | Stable | Supported |
| **Zurich** | 2025-03 | Stable | **Target Release** |

---

## 5. Integration Points

| Integration | Protocol | Direction | Purpose | Authentication |
|------------|----------|-----------|---------|---------------|
| ServiceNow Instance | HTTPS REST (Table API) | Inbound (read) | Fetch failed security migration jobs | HTTP Basic Auth |
| Local Filesystem | File I/O | Outbound (write) | Save JSON + HTML reports | N/A (local) |
| stdout | Console | Outbound | Print report summary and JSON dump | N/A (local) |

### Optional Future Integrations

| Integration | Purpose | Effort |
|------------|---------|--------|
| Splunk / Datadog | Structured log forwarding | Low |
| Grafana | Dashboard for migration job health | Medium |
| ServiceNow Alert Management | Auto-create incidents for failed jobs | Medium |
| CI/CD (GitHub Actions) | Automated scanning in deployment pipeline | Low |

---

## 6. Risk of Breaking Changes

| Dependency | Breaking Change Risk | Mitigation |
|-----------|---------------------|------------|
| `requests` library | Low — mature, stable API | Pin version in `requirements.txt` |
| ServiceNow Table API | Low — backward compatible across releases | Monitor ServiceNow release notes |
| `sys_schedule_entry` schema | Low — core platform table | Schema changes are rare and announced |
| Python stdlib (`dataclasses`, `pathlib`) | None — stdlib modules | Python guarantees backward compatibility within major versions |
