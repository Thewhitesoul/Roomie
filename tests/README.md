# Roomie Requirements-Based Testing and Integration Plan

## 1. Purpose

This document defines the functional testing and integration plan for the Roomie semester MVP. It translates the requirements in `docs/requirements.md` into testable checks and gives the team a consistent process for reviewing features before they are merged into `main`.
The current implementation and final local execution report are in
[the integration audit](../docs/code-and-tests.md): 403 active pytest tests and
64 Chrome scenarios pass. Run `python -m pytest -q` and
`python tests/browser/run_profile.py` from the repository root using the installed
environment. Browser prerequisites and the two-user manual steps are documented
there and in the root README. The legacy JSON-storage sources were removed;
active discovery is defined by the repository's pytest.ini.

## 2. Scope

The MVP covers requirements FR-01 through FR-11:

- User registration, login, and logout
- Profile creation and editing
- Lifestyle, interests, housing needs, and preferences
- Required-field validation
- Roommate discovery and filtering
- Safe profile display and privacy
- Sending, changing, and removing interest
- Preventing self-interest
- Protecting authenticated pages

Room listings, messaging, reporting, payments, verification, and other full-system features are outside the MVP testing scope.

## 3. Test Environment

- Python and Flask application
- SQLite database
- pytest for automated tests
- Flask test client for route and session testing
- Chrome, Firefox, Edge, and Safari when available
- macOS and Windows development environments
- Separate temporary SQLite databases for automated tests
- Seeded test accounts containing no real personal information

Automated tests must not use the local development database. Tests must be independent and reset their data before each run.

## 4. Requirements Traceability

| Requirement | Test objective | Test type | Expected result |
| --- | --- | --- | --- |
| FR-01 | Submit valid and invalid registration information. | Automated and manual | A valid account is created once. Missing or duplicate required data is rejected clearly. |
| FR-02 | Log in with correct and incorrect credentials, then log out. | Automated and manual | Correct credentials create a session. Incorrect credentials fail without revealing whether an account exists. Logout ends the session. |
| FR-03 | Create and edit a profile while authenticated. | Automated and manual | Saved profile information is displayed correctly and later edits replace the intended values. |
| FR-04 | Save interests, lifestyle information, housing needs, and preferences. | Automated | All supported fields persist and remain connected to the correct user. |
| FR-05 | Submit each required profile field as empty. | Automated and manual | The request is rejected, the missing field is identified, and no partial record is stored. |
| FR-06 | Filter real SQLite profiles by profile budget, location, and interests. | Automated and manual | Only profiles satisfying those filters are returned; lifestyle preferences do not currently affect compatibility. |
| FR-07 | View another roommate profile. | Automated and manual | Relevant profile data is visible, but email, password hash, and private login data are not exposed. |
| FR-08 | Show interest in another user. | Automated | One valid interest record connects the authenticated sender and selected receiver. |
| FR-09 | Change and remove existing interest. | Automated | The correct record changes or is removed without affecting another user's records. |
| FR-10 | Attempt to show interest in the authenticated user's own profile. | Automated | The request is rejected and no self-interest record is stored. |
| FR-11 | Open protected profile and matching pages without a session. | Automated and manual | The user is redirected to login or receives the intended unauthorized response. |

## 7. Nonfunctional Tests

###7.1 Performance
Result (Nov 28, 2026): with 500 seeded profiles, a match search completed in about 6 ms (median) using the Flask test client. Target met.
- Measure normal page requests during team testing; at least 95% should complete within three seconds.
- Seed 500 profiles and verify a supported match search completes within two seconds.
- Confirm every submitted form displays success or error feedback.

### 7.2 Reliability

- Invalid input must not create partial account or profile records.
- Failed database writes must be rolled back.
- Critical automated tests must pass before the MVP demonstration.
- Defects must be recorded in Trello with reproduction steps and assigned owners.

### 7.3 Security and Privacy

- Passwords must be hashed and never displayed or logged in plaintext.
- Protected routes must reject unauthenticated requests.
- SQL operations must use parameterized queries.
- Inputs must be checked for length limits, unexpected values, and unsafe characters.
- Secret keys, virtual environments, and SQLite database files must not be committed.
- Login errors must not reveal whether an account exists.

### 7.4 Interface and Compatibility

- Test layouts at approximately 360px and 1280px viewport widths.
- Required fields must have visible labels.
- Registration, profile, preference, and matching workflows must support keyboard navigation.
- Error messages must identify the field or action requiring correction.
- Test current team versions of Chrome, Firefox, Edge, and Safari when available.

## 8. Integration and Pull Request Process

1. Pull the latest `main` before beginning work.
2. Implement or test one focused feature on a separate branch.
3. Run the related automated tests locally.
4. Run critical tests using a temporary SQLite database.
5. Manually test the affected workflow.
6. Open a pull request describing the related requirement IDs.
7. Review code changes, test results, and database effects.
8. Fix failures on the feature branch and rerun tests.
9. Merge only when the reviewer confirms critical tests pass and no secrets or local database files are exposed.

## 9. Test Execution and Reporting

| Test ID | Requirement(s) | Result | Notes (automated coverage) |
|---|---|---|---|
| TC-01 | FR-01 | Pass | `tests_auth.py`, `test_profile_onboarding.py`, `test_auth_browser.py` |
| TC-02 | FR-02 | Pass | `tests_auth.py` (login tests), `test_auth_browser.py` |
| TC-03 | FR-02 | Pass | `tests_auth.py::test_logout`, `test_auth_browser.py::test_real_registration_login_logout_navigation` |
| TC-04 | FR-03, FR-04 | Pass | `test_profiles.py`, `test_profile_onboarding.py`, `test_profile_frontend.py` |
| TC-05 | FR-03 | Pass | `test_profiles.py` (update tests), `test_profile_frontend.py::test_create_read_update_same_profile` |
| TC-06 | FR-05 | Pass | `test_profile_onboarding.py::test_create_requires_all_onboarding_fields`, `::test_required_values_and_constraints` |
| TC-07 | FR-03, FR-04, FR-05 | Pass | `test_db.py::test_data_survives_restart`, `test_preferences.py::test_persistence` |
| TC-08 | FR-06 | Pass | `test_matches.py`, `test_matching_frontend.py`, `test_integration_audit.py` |
| TC-09 | FR-07 | Pass | `test_profile_onboarding.py::test_public_profile_does_not_expose_credentials`, `test_interest.py::test_list_shows_safe_fields_only` |
| TC-10 | FR-08 | Pass | `test_interest.py::test_show_interest`, `test_interest_frontend.py` |
| TC-11 | FR-09 | Pass | `test_interest.py::test_withdraw` (an interest is changed by withdrawing and re-sending it) |
| TC-12 | FR-09 | Pass | `test_interest.py::test_withdraw_breaks_mutual`, `::test_cannot_withdraw_someone_elses_interest` |
| TC-13 | FR-06, FR-10 | Pass | `test_interest.py::test_cannot_show_interest_in_self`, `test_matches.py::test_never_shows_my_own_profile` |
| TC-14 | FR-11 | Pass | `test_auth_browser.py::test_private_pages_require_real_session`, `test_home.py::test_matching_pages_require_login_and_are_read_only` |
Manual browser steps for each test case are recorded separately in Section 13 (Pending Testing Work).

## 10. Defect Reporting

Each defect should include:

- Short descriptive title
- Related requirement ID
- Test environment and browser
- Steps to reproduce
- Expected result
- Actual result
- Severity: critical, major, normal, or minor
- Screenshot or error output when useful
- Assigned owner
- Retest status

A critical defect blocks authentication, corrupts or exposes data, bypasses authorization, or prevents the main MVP workflow. Critical defects must be fixed before the MVP demonstration.

## 11. Entry, Exit, and Completion Criteria

Testing can begin when a requirement has an implemented route or interface and a repeatable setup process.

A feature is ready for review when:

- Its requirement-based tests pass.
- No critical or major defect remains open.
- Invalid input is handled without partial storage.
- Authentication and privacy checks pass where applicable.
- Manual browser behavior matches the requirement.
- Setup and test instructions are updated.
- The pull request identifies the tested requirement IDs.

The MVP testing phase is complete when:

- Every MVP requirement is mapped to at least one test.
- All applicable functional tests have been executed.
- Failed tests and unresolved defects are documented.
- Integration checklist items are verified or recorded as not run.
- Supported macOS and Windows environments have been tested.
- Results have been reviewed before the MVP demonstration.

## 12. Current Dependencies and Responsibilities

Test cases and traceability can be prepared before backend implementation is complete.

Final automated integration tests depend on stable Flask routes, SQLite schema, validation rules, and service behavior.


The backend, frontend, and SQLite integration are complete, and the automated suite runs against the implemented Flask routes, schema, and validation rules.
**Important:** Requirement IDs FR-01 through FR-11 were verified against `docs/requirements.md` on November 28, 2026. FR-12 through FR-14 are full-system features outside the MVP scope.
## 13. Initial Testing Results – November 28, 2026

### Test Environment
- Python 3.13.5
- Flask 3.1.3
- Pytest 9.2.0

### Initial Test Results
Command: `python -m pytest -q`

- Tests collected: 403
- Passed: 403
- Failed: 0

### Tests Verified
All 403 automated tests pass on `Demo-main_version`, covering the database, backend, and HTML pages:
- Registration, login, and logout.
- Profile creation and editing.
- Preferences and SQLite persistence.
- Roommate matching and filtering.
- Profile privacy and ownership.
- Interest creation, changes, and removal.
- Self-interest prevention.
- Protected-page authorization.

### Current Limitations
- Roommate discovery filters by profile budget, location, and interests; lifestyle preferences are stored but do not yet affect matching.
- The Python tests check the HTML that Flask returns but do not run JavaScript. JavaScript behavior is covered by the separate Chrome scenarios in `tests/browser/`.
- The demo database contains fake seeded users (`@example.com` emails) rather than real student data.


### Pending Testing Work
- Run the Chrome scenarios with `python tests/browser/run_profile.py` (requires Node 24 and Chrome).
- Complete the two-user manual flow on both macOS and Windows.
- Test in Firefox, Edge, and Safari.
- Check layouts at 360px and 1280px, and keyboard navigation.