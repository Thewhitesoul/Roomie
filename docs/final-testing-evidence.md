# CM333 Milestone 7/8 — Final Testing Evidence and Requirement Analysis

> **Evidence boundary:** This document packages testing evidence already recorded for the team's working `Demo-main_version` branch; it does not claim new tests were run while preparing this document. Automated test outcomes below were reported in `tests/README.md` on November 28, 2026: **403 collected, 403 passed, 0 failed** with Python 3.13.5, Flask 3.1.3, pytest 9.2.0. The separate **64 Chrome scenarios** came from the earlier integration audit and have not been re-executed on this exact demo commit. Manual Windows and cross-browser checks remain unverified.

## 1. Test plan and scope

**Requirements basis:** `docs/requirements.md`, especially FR-01 through FR-11, section 8 UI constraints, and section 10 performance/security/reliability. The full requirements traceability matrix and integration checklist are in `tests/README.md`. The following focuses on **one important requirement**, as required by CM333 Milestone 7 and reiterated for Milestone 8.

**Selected requirement — FR-06:** “The system shall allow a user to find or filter potential roommates using selected preferences.”

**System under test:** authenticated `GET /matches` API with SQLite-backed profiles and `GET /find-roommates` UI. Filters use **profile budget**, location and interests. Matching ranks results by shared profile interests. Lifestyle preferences are stored and displayed, but **are not ranking factors**.

**Environment and dataset:** pytest isolated temporary SQLite files; the existing `town` fixture in `src/roomie/tests/test_matches.py` creates Stuti (Topeka, $600, gaming/cooking), Rajju (Lawrence, $900, hiking), Swikar (Topeka, $700, gaming), and logged-in Arpan (Topeka, $700, gaming/cooking). No student accounts or live database are used in these tests.

**Execution command (repository root):** `python -m pytest -q`; for this focused set: `python -m pytest src/roomie/tests/test_matches.py src/roomie/tests/test_matching_frontend.py -q`.

## 2. Ten detailed, executable test cases for FR-06

“Actual” is taken from the team's **reported successful November 28 complete pytest run**, which included the referenced tests. These are not new manual test observations. Expected names are drawn from the committed test assertions.

| ID | Setup and test action | Expected result | Actual result / evidence |
|---|---|---|---|
| FR06-01 — Baseline discovery | Use the logged-in Arpan fixture; request `GET /matches` without filters. | HTTP 200; return exactly Stuti, Swikar and Rajju; exclude Arpan's own profile. | **Pass (reported)** — `test_never_shows_my_own_profile`. |
| FR06-02 — Shared-interest ranking | Same fixture; request `GET /matches` with no filters. | Order: Stuti (2 shared interests), Swikar (1), Rajju (0). | **Pass (reported)** — `test_ranked_by_shared_interests`, `test_shows_which_interests_are_shared`. |
| FR06-03 — Maximum budget | Request `GET /matches?max_budget=700`. | Stuti and Swikar only; exclude Rajju at $900. | **Pass (reported)** — `test_filter_max_budget`. |
| FR06-04 — Minimum budget | Request `GET /matches?min_budget=800`. | Rajju only, at $900. | **Pass (reported)** — `test_filter_min_budget`. |
| FR06-05 — Inclusive budget range | Request `GET /matches?min_budget=650&max_budget=750`. | Swikar only, at $700. | **Pass (reported)** — `test_filter_budget_range`. |
| FR06-06 — Case-insensitive location | Request `GET /matches?location=TOPEKA`; repeat with `location=lawrence`. | Topeka gives Stuti then Swikar; Lawrence gives Rajju. Case does not change filtering. | **Pass (reported)** — `test_filter_location_is_case_insensitive_and_partial`. |
| FR06-07 — One interest | Request `GET /matches?interest=hiking`. | Rajju only. | **Pass (reported)** — `test_filter_one_interest`. |
| FR06-08 — Multiple interests | Request `GET /matches?interest=hiking&interest=cooking`. | OR semantics: Stuti and Rajju, ranked in that order. | **Pass (reported)** — `test_filter_several_interests_means_any`. |
| FR06-09 — Combined filters | Request `GET /matches?location=topeka&max_budget=650`. | Stuti only, meeting both conditions. | **Pass (reported)** — `test_filters_combine`. |
| FR06-10 — Invalid range | Request `GET /matches?min_budget=900&max_budget=500`. | HTTP 400 and JSON error; no misleading match results or server crash. | **Pass (reported)** — `test_bad_filters_return_400` (parameterized case); HTML error handling also tested in `test_invalid_filters_show_api_error`. |

**Further FR-06 evidence already in repository:** `test_limit`, `test_budget_filter_skips_profiles_without_budget`, `test_sql_injection_in_location_is_just_text`, `test_filters_use_existing_api` (eight parameterized cases), `test_real_results_preserve_ranking_and_profile_links`, plus numeric overflow regressions in `test_integration_audit.py`.

### Repeatable manual FR-06 validation (not claimed completed)

1. Launch the application using README instructions with a disposable SQLite database (or approved demo seed). Log in with a completed profile and confirm another profile is available.
2. Open **Find Roommates** and record the unfiltered cards; confirm your own profile is absent.
3. Set maximum budget, minimum budget, a location, and interests separately; compare displayed cards against matching saved profile fields.
4. Combine filters; remove filters; verify correct results and a clear “no roommates” state.
5. Submit invalid budget text/range; verify field feedback, no 500 error, and unchanged database.
6. Open a result and verify the profile link refers to the right person, with no private account credentials.

Record operator, date, operating system, browser, screenshots, and expected/actual results in the final team's manual evidence. **Windows, Firefox, Safari, Edge, and a final two-user browser run on the demo branch are not marked passed without evidence.**

## 3. Cyclomatic-complexity and statement-coverage analysis

**Function chosen:** `withdraw_interest(user_id)` in `src/roomie/app/interests.py` (excluding the Flask authentication decorator). It deletes an outgoing interest owned by the current authenticated user, never another user's interest.

**Control-flow decisions:** two `if` statements:

1. `if user_id > SQLITE_MAX_INTEGER` — reject IDs outside SQLite's supported range.
2. `if cur.rowcount == 0` — reject withdrawal if no outgoing interest was deleted.

For this structured, loop-free function, cyclomatic complexity **V(G) = decisions + 1 = 2 + 1 = 3**. Equivalently, three linearly independent paths cover the two early returns and the successful deletion.

| Case | Path exercised | Preconditions and action | Expected result | Recorded actual / evidence |
|---|---|---|---|---|
| CC-01 | Oversized user ID (first `if` true) | Authenticated user; `DELETE /interest/9223372036854775808`. | 404, no database deletion attempted. | **Pass (reported)** — `test_out_of_range_and_overlong_ids_are_404` in `test_integration_audit.py`. |
| CC-02 | Normal ID, no matching outgoing interest (second `if` true) | Authenticated Arpan; no interest in Stuti; `DELETE /interest/<stuti_user_id>`. | 404 with “You haven't shown interest in this user.” | **Pass (reported)** — `test_withdraw_nothing` in `test_interest.py`. |
| CC-03 | Normal ID, existing outgoing interest (both `if` false) | Arpan first sends interest to Stuti; then deletes it. | 200 with withdrawal confirmation; outgoing interest disappears. | **Pass (reported)** — `test_withdraw` in `test_interest.py`. |

**Statement coverage rationale:** CC-01 executes the oversized-ID rejection statement; CC-02 executes the database deletion/commit and missing-record return; CC-03 executes the database deletion/commit and successful return. Together these test cases execute every executable statement in this function at least once. This is a **source-level statement-coverage design**, not a measured percentage from a coverage instrument. It does not claim to cover the decorators, SQLite driver internals, or exception behavior outside this function.

**Focused verification command:** `python -m pytest src/roomie/tests/test_interest.py src/roomie/tests/test_integration_audit.py -q`. A coverage measurement may be produced separately with `pytest-cov` if the team installs it; none is claimed here.

## 4. Risks and mitigation (Milestone 7, at least 100 words)

Roomie's most significant risks concern data integrity, authentication, privacy, integration, deployment, and test reliability. A mismatch between a profile ID and a user ID can direct an interest action to the wrong person, so the frontend and backend must preserve distinct IDs and test the request target explicitly. Incorrect session handling or CSRF tokens may let unauthorized requests through or prevent legitimate edits; route guards, ownership tests, CSRF checks, and two-account scenarios reduce that risk. SQLite data could be lost through destructive initialization, accidental replacement of the instance database, or nonpersistent hosting. The team should back up development data, use non-destructive migrations, keep automated tests on isolated temporary databases, and confirm persistence across restarts. Demo accounts with shared known passwords are appropriate only on disposable test databases; they must never be treated as secure public user accounts. Browser compatibility and keyboard accessibility remain possible defects because the strongest browser evidence is Chrome-based. Before final release, test an independent checkout on Windows, repeat the manual two-user flow, and record any unsupported browser rather than assuming a pass. Finally, merging older pull requests could silently reintroduce outdated authentication or schema code; review the tested release candidate and reconcile superseded PRs before finalizing `main`.

## 5. Test types, outcomes, defects and unresolved verification

| Test category | Existing source of evidence | Outcome |
|---|---|---|
| Automated unit/API/integration/security tests | `tests/README.md` November 28; `src/roomie/tests/` | **403/403 passed**, 0 failed, on `Demo-main_version` per team's recorded execution. |
| Chrome browser end-to-end scenarios | `docs/code-and-tests.md`, prior frontend integration audit | **64/64 passed**, 0 failed on the earlier integration revision; **not rerun on current demo revision** in the record. |
| Database integrity and local persistence | `docs/code-and-tests.md` (Stuti's independent verification) | Local profile/preference values persisted after Flask restart; hosted persistence unverified. |
| Performance | `tests/README.md` November 28 | 500 seeded profiles, matching query approximately 6 ms (local Flask test client only), under 2 s target. |
| Final two-user manual browser demonstration | `tests/README.md` pending section | **Not independently documented as completed on latest demo commit**. |
| Windows + Firefox/Safari/Edge | `tests/README.md` pending section | **Not documented as executed**; do not claim pass. |
| GitHub Actions CI | GitHub repository workflow runs | No GitHub Actions runs recorded at audit time. |

**Defect reporting:** Earlier malformed numeric input, oversized-ID errors, and profile-budget precision issues were marked fixed during the integration audit (`docs/code-and-tests.md`), with pytest regressions recorded. No new failures were observed by creating this documentation, because no new test execution is claimed. Any manual failure must be recorded with steps, expected/actual behavior, severity, assigned owner, fix commit, and retest result; do not silently mark pending checklist items complete.

## 6. Final submission linkage

- Requirements: `docs/requirements.md` (FR-01–FR-11 and section 10).
- Test plan, test-case inventory, and reported execution: `tests/README.md`.
- Detailed single-requirement cases (FR-06), 100+ word risks, cyclomatic analysis, statement coverage, and explicit evidence boundaries: **this document**.
- Backend tests: `src/roomie/tests/`; browser scenarios: `tests/browser/`.
- Integration audit and exact manual two-user checklist: `docs/code-and-tests.md`.

**Submission guidance:** Include this document as a section or appendix of the final project report, not only as a GitHub link. Include actual dated manual evidence only if a teammate ran it. Presentation and live demo were already completed; this document does not modify them.
