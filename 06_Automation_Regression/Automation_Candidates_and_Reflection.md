# Automation Candidates, Approach and Reflection

## 1. Which tests we automated and why

We reviewed every manual test from Weeks 1–5 against four criteria: **repetition** (run on every change), **stability** (expected result does not change), **criticality** (high-risk feature) and **regression value** (likely to break again).

| Candidate group | Repetition | Stable | Critical | Regression value | Decision |
|---|---|---|---|---|---|
| BVA / EP on registration and urgency | High | Yes | Yes | Every failed boundary | Automate (PyTest) |
| helpers.py rules | High | Yes | Yes | Yes | Automate (unit) |
| API happy and negative paths | High | Yes | Yes | Yes | Automate (Flask client) |
| Cross-user / injection / XSS checks | Medium | Yes | Critical | Yes | Automate (security) |
| Main UI journeys | Medium | Mostly | Yes | Yes | Automate 10 (Selenium, POM) |
| Look and feel, usability judgement | Low | No | – | – | Manual |
| WCAG judgement (contrast, screen reader) | Low | – | – | – | Manual + axe |
| One-off browser checks | Low | – | – | – | Manual smoke |
| Debugger exposure (TC-SEC-013) | Once | – | – | – | Manual (needs browser + debug server) |

**Result:** 147 of 184 cases (79.9%) are automated.

## 2. Test pyramid

| Layer | Tool | Tests | Run time |
|---|---|---|---|
| UI / end-to-end (few) | Selenium WebDriver + Page Object Model | 10 | ≈ 20 s |
| API / integration | PyTest + Flask test client (forms, API, security) | 108 | ≈ 13 s |
| Unit (many) | PyTest | 29 | < 1 s |

Every test starts with a fresh temporary database, so tests never depend on each other. The Page Object Model keeps all locators in `pages/`, so a renamed button needs one fix in one file. Routes and field names live in `qa_config.py` for the same reason.

## 3. Reflection

**Benefits**
- The 137 non-UI tests run in about 13 seconds, so we re-ran them many times and got identical results.
- Generating spreadsheets, the RTM and metrics from one catalogue and the PyTest results kept IDs and statuses consistent across artefacts.
- The 24 failing regression tests become ready-made confirmation tests once the developers fix the defects.

**Limitations**
- Scripts took longer to write than one manual run, so they pay off only after several runs.
- One Selenium test was flaky until explicit waits and a retry were added.
- Automation cannot judge usability or visual quality, and 100% coverage did not mean correct code (DEF-001 to 003 hide inside fully covered code).
- Tests are coupled to routes and field names. `qa_config.py` limits that coupling but cannot remove it.
