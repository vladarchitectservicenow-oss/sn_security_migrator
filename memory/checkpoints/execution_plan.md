# sn_security_migrator — Execution Plan

**Product:** sn_security_migrator  
**Scope:** `x_sn_security_migrator`  
**Author:** Vladimir Kapustin  
**License:** AGPL-3.0  
**Last Updated:** 2026-06-02

---

## Phase Overview

| Phase | Name | Status | Owner | Timeline |
|-------|------|--------|-------|----------|
| 1 | Analysis & Discovery | ✅ Complete | Automated | 2026-05-16 |
| 2 | Validation SOP | ✅ Complete | Automated | 2026-05-16 |
| 3 | Playwright/PDI Testing | ⬜ Not Started | QA | Q3 2026 |
| 4 | Code Refactoring | 🟡 In Progress | Dev | Q3 2026 |
| 5 | README Expansion | ✅ Complete | Docs | 2026-05-16 |
| 6 | Quality Assurance | ✅ Complete | QA | 2026-06-02 |
| 7 | Git Operations | 🟡 In Progress | DevOps | 2026-06-02 |
| 8 | Completion | 🟡 In Progress | PM | 2026-06-02 |

---

## Phase 1: Analysis & Discovery ✅

| Task ID | Task | Owner | Status | Deliverable |
|---------|------|-------|--------|-------------|
| A1.1 | Clone repository and inspect structure | Automated | ✅ Done | Repository at `/home/crixus/sn_security_migrator` |
| A1.2 | Identify framework and technology stack | Automated | ✅ Done | Python 3.10+, `requests`, `unittest` |
| A1.3 | Audit existing documentation (stub detection) | Automated | ✅ Done | Identified 8 skeletal docs requiring replacement |
| A1.4 | Analyze source code (`src/scanner.py`) | Automated | ✅ Done | 136 lines, 4 dataclasses, REST-based scanner |
| A1.5 | Analyze test suite (`tests/test_security_migrator.py`) | Automated | ✅ Done | 10 tests covering classification, fix scripts, mock runs |
| A1.6 | Create architecture summary | Automated | ✅ Done | `memory/checkpoints/architecture_summary.md` |
| A1.7 | Create dependency report | Automated | ✅ Done | `memory/checkpoints/dependency_report.md` |
| A1.8 | Create risk report (12 risks) | Automated | ✅ Done | `memory/checkpoints/risk_report.md` |

**Milestone M1:** Architecture documented, risks identified ✅

---

## Phase 2: Validation SOP ✅

| Task ID | Task | Owner | Status | Deliverable |
|---------|------|-------|--------|-------------|
| V2.1 | Create test suite SOP (12 scenarios T01–T12) | Automated | ✅ Done | `Validation/TEST CASES/sn_security_migrator/test_suite_SOP.md` |
| V2.2 | Create regression cases (8 cases R01–R08) | Automated | ✅ Done | `Validation/TEST CASES/sn_security_migrator/regression_cases.md` |
| V2.3 | Create edge cases (8 cases E01–E08) | Automated | ✅ Done | `Validation/TEST CASES/sn_security_migrator/edge_cases.md` |
| V2.4 | Create validation checklist (60+ items) | Automated | ✅ Done | `Validation/TEST CASES/sn_security_migrator/validation_checklist.md` |
| V2.5 | Run existing test suite | Automated | ✅ Done | 10/10 PASS |
| V2.6 | Verify test coverage completeness | Automated | ✅ Done | Classification (5 types), fix scripts (6 types), mock run, HTML render |

**Milestone M2:** All validation documentation complete ✅

---

## Phase 3: Playwright/PDI Testing ⬜

| Task ID | Task | Owner | Status | Deliverable |
|---------|------|-------|--------|-------------|
| P3.1 | Set up Playwright environment | QA | ⬜ Not Started | `playwright.config.js` |
| P3.2 | Write PDI login test | QA | ⬜ Not Started | `tests/playwright/test_pdi_login.py` |
| P3.3 | Write table accessibility test | QA | ⬜ Not Started | `tests/playwright/test_table_access.py` |
| P3.4 | Write end-to-end workflow test | QA | ⬜ Not Started | `tests/playwright/test_e2e_workflow.py` |
| P3.5 | Run Playwright tests against dev instance | QA | ⬜ Not Started | Test report |

**Milestone M3:** Playwright tests pass on ServiceNow PDI ⬜

---

## Phase 4: Code Refactoring 🟡

| Task ID | Task | Owner | Status | Deliverable |
|---------|------|-------|--------|-------------|
| R4.1 | Add `requirements.txt` with pinned versions | Dev | ⬜ Not Started | `requirements.txt` |
| R4.2 | Extract `FAILURE_TYPES` to external config | Dev | ⬜ Not Started | `failure_patterns.yaml` |
| R4.3 | Add retry logic with `urllib3.Retry` | Dev | ⬜ Not Started | Updated `_get` method |
| R4.4 | Add CLI argument parser (`argparse`) | Dev | ⬜ Not Started | `src/cli.py` |
| R4.5 | HTML-escape report content | Dev | ⬜ Not Started | `html.escape()` in `_render_html` |
| R4.6 | Remove hardcoded default password | Dev | ⬜ Not Started | Cleaned `scanner.py` defaults |
| R4.7 | Add type hints to all methods | Dev | ⬜ Not Started | Full typing coverage |

**Milestone M4:** Code quality improvements complete 🟡

---

## Phase 5: README Expansion ✅

| Task ID | Task | Owner | Status | Deliverable |
|---------|------|-------|--------|-------------|
| D5.1 | Expand README to 2000+ words | Docs | ✅ Done | 334 lines, ~3500 words |
| D5.2 | Add detailed architecture diagram (Mermaid) | Docs | ✅ Done | Multi-layer architecture diagram |
| D5.3 | Add installation guide (3 methods) | Docs | ✅ Done | Studio, Update Sets, Git Integration |
| D5.4 | Add configuration deep dive | Docs | ✅ Done | 7 properties, 3 roles |
| D5.5 | Add expanded troubleshooting matrix | Docs | ✅ Done | 6 symptoms with root cause/resolution/prevention |
| D5.6 | Add multi-year ROI projection | Docs | ✅ Done | 3-year projection table |
| D5.7 | Add glossary of ServiceNow terms | Docs | ✅ Done | 11 terms defined |
| D5.8 | Add acknowledgments section | Docs | ✅ Done | Community and contributor acknowledgments |

**Milestone M5:** README comprehensive and polished ✅

---

## Phase 6: Quality Assurance ✅

| Task ID | Task | Owner | Status | Deliverable |
|---------|------|-------|--------|-------------|
| Q6.1 | Fix copyright headers (src/*.py, tests/*.py) | Automated | ✅ Done | `Copyright (C) 2026 Vladimir Kapustin` + `SPDX-License-Identifier: AGPL-3.0` |
| Q6.2 | Verify no "Vladimir K." abbreviation | Automated | ✅ Done | 0 occurrences found |
| Q6.3 | Verify LICENSE matches README license section | Automated | ✅ Done | Both AGPL-3.0 |
| Q6.4 | Create `.gitignore` | Automated | ✅ Done | 6 patterns |
| Q6.5 | Run test suite | Automated | ✅ Done | 10/10 PASS |
| Q6.6 | Create `DONE.marker` | Automated | ✅ Done | Root-level marker file |
| Q6.7 | Verify all Phase 1 docs non-skeletal (>500 bytes) | Automated | ✅ Done | All 4 docs > 1000 bytes |

**Milestone M6:** Quality gates passed ✅

---

## Phase 7: Git Operations 🟡

| Task ID | Task | Owner | Status | Deliverable |
|---------|------|-------|--------|-------------|
| G7.1 | Stage all changes (`git add -A`) | DevOps | 🟡 In Progress | Staged changes |
| G7.2 | Commit with descriptive message | DevOps | 🟡 In Progress | Commit SHA |
| G7.3 | Push to `main` branch | DevOps | 🟡 In Progress | Remote updated |
| G7.4 | Verify remote reflects all changes | DevOps | 🟡 In Progress | GitHub web UI check |

**Milestone M7:** All changes live on GitHub 🟡

---

## Phase 8: Completion 🟡

| Task ID | Task | Owner | Status | Deliverable |
|---------|------|-------|--------|-------------|
| C8.1 | Verify `DONE.marker` present in root | PM | 🟡 In Progress | Confirmation |
| C8.2 | Final summary report | PM | 🟡 In Progress | Task completion summary |

**Milestone M8:** Pipeline fully complete 🟡

---

## ASCII Dependency Graph

```
Phase 1 (Analysis) ──┬──▶ Phase 2 (Validation SOP)
                     │         │
                     │         ▼
                     │    Phase 3 (Playwright) ──┐
                     │         │                  │
                     │         ▼                  │
                     ├──▶ Phase 4 (Refactoring) ◀─┘
                     │         │
                     │         ▼
                     ├──▶ Phase 5 (README) ──────┐
                     │         │                  │
                     │         ▼                  │
                     └──▶ Phase 6 (QA) ◀─────────┘
                               │
                               ▼
                          Phase 7 (Git)
                               │
                               ▼
                          Phase 8 (Completion)
```

---

## Resource Estimates

| Phase | Person-Hours | Automation Hours | Total Hours |
|-------|-------------|-----------------|-------------|
| Phase 1: Analysis | 2h | 1h | 3h |
| Phase 2: Validation SOP | 3h | 2h | 5h |
| Phase 3: Playwright Testing | 8h | 0h | 8h |
| Phase 4: Code Refactoring | 12h | 0h | 12h |
| Phase 5: README Expansion | 4h | 3h | 7h |
| Phase 6: Quality Assurance | 2h | 1h | 3h |
| Phase 7: Git Operations | 1h | 0.5h | 1.5h |
| Phase 8: Completion | 0.5h | 0.5h | 1h |
| **Total** | **32.5h** | **8h** | **40.5h** |
