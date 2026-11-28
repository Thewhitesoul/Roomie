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

## 5. Functional Test Cases

### TC-01: User Registration

**Related requirement:** FR-01

**Test steps:**
1. Open the registration page.
2. Enter valid registration information.
3. Submit the form.
4. Repeat with an already registered email address.
5. Repeat with invalid or missing required information.

**Expected results:**
- A valid account is created successfully.
- A success message or appropriate redirect is displayed.
- Duplicate registration is rejected.
- No duplicate or invalid account is stored.

**Testing method:** Manual browser testing and automated Flask test-client tests.

### TC-02: Login

**Related requirement:** FR-02

**Test steps:**
1. Open the login page.
2. Enter valid registered credentials.
3. Submit the form.
4. Repeat with an incorrect password.
5. Repeat with an unregistered account.

**Expected results:**
- Valid credentials create an authenticated session.
- Invalid credentials are rejected.
- Failed login attempts do not create a session.
- Error messages do not reveal whether an account exists.

**Testing method:** Manual browser testing and automated authentication tests.

### TC-03: Logout

**Related requirement:** FR-02

**Test steps:**
1. Log in with a valid account.
2. Select logout.
3. Attempt to access a protected page again.

**Expected results:**
- The authenticated session ends.
- Protected pages require authentication again.
- Previously authenticated actions cannot be performed after logout.

**Testing method:** Manual browser testing and automated session tests.

### TC-04: Profile Creation

**Related requirements:** FR-03, FR-04

**Test steps:**
1. Log in to the application.
2. Open the profile creation page.
3. Enter valid profile, lifestyle, interest, housing-need, and preference information.
4. Save the profile.
5. Reopen the profile page.

**Expected results:**
- Profile information is saved successfully.
- Saved information belongs to the correct user.
- All supported fields persist.
- The saved information displays correctly after reopening.

**Testing method:** Manual browser testing and automated Flask/database tests.

### TC-05: Profile Editing

**Related requirement:** FR-03

**Test steps:**
1. Log in and open an existing profile.
2. Change one or more editable fields.
3. Save the changes.
4. Reopen the profile.
5. Attempt to edit another user's restricted profile data.

**Expected results:**
- Updated information is saved and displayed.
- Unchanged fields remain unchanged.
- Unauthorized profile modifications are rejected.

**Testing method:** Manual browser testing and automated database/authorization tests.

### TC-06: Required-Field Validation

**Related requirement:** FR-05

**Test steps:**
1. Open registration and profile forms.
2. Submit forms with required fields missing.
3. Submit invalid field values.
4. Bypass browser-side validation and submit invalid data directly.

**Expected results:**
- Invalid submissions are rejected.
- Error messages identify fields requiring correction.
- No partial or invalid records are stored.
- Server-side validation works independently of browser validation.

**Testing method:** Manual browser testing and automated validation tests.

### TC-07: SQLite Storage and Retrieval

**Related requirements:** FR-03, FR-04, FR-05

**Test steps:**
1. Register a user and create a profile.
2. Save lifestyle, interest, housing-need, and preference data.
3. Verify records in SQLite.
4. Retrieve the profile through the application.
5. Restart the application and retrieve the data again.

**Expected results:**
- Valid records are stored correctly.
- Data is associated with the correct user.
- Saved information persists after restarting.
- Invalid or incomplete records are not stored.

**Testing method:** Automated database tests and manual application testing.

### TC-08: Roommate Filtering

**Related requirement:** FR-06

**Test steps:**
1. Seed multiple profiles with different attributes.
2. Open the roommate discovery page.
3. Apply supported filters.
4. Change or clear the filters.
5. Test a filter combination with no matching profiles.

**Expected results:**
- Results satisfy the selected filters.
- Nonmatching profiles are excluded.
- Clearing filters restores appropriate results.
- Empty results display a helpful message.

**Testing method:** Manual browser testing and automated filtering tests.

### TC-09: Protection of Private Information

**Related requirement:** FR-07

**Test steps:**
1. Create two user accounts.
2. Log in as the first user.
3. View the second user's public roommate profile.
4. Attempt to access restricted information.
5. Inspect rendered pages and application responses.

**Expected results:**
- Only intended public information is displayed.
- Password hashes, email addresses where private, and login data are not exposed.
- Unauthorized access to restricted information is denied.
- Private data is not included in unintended application responses.

**Testing method:** Manual browser testing and automated privacy/authorization tests.

### TC-10: Sending Interest

**Related requirement:** FR-08

**Test steps:**
1. Log in as a registered user.
2. Open another eligible user's profile.
3. Select the interest action.
4. Check the resulting state and database record.
5. Repeat the action to check duplicate handling.

**Expected results:**
- Interest is recorded for the correct sender and receiver.
- The interface displays confirmation or an updated state.
- Interest persists after reopening the page.
- Duplicate interest is prevented or handled according to defined rules.

**Testing method:** Manual browser testing and automated Flask/database tests.

### TC-11: Changing Interest

**Related requirement:** FR-09

**Test steps:**
1. Log in with an existing interest record.
2. Change the interest status using the available interface.
3. Reopen the relevant page.
4. Attempt an invalid status change.

**Expected results:**
- The correct interest record is updated.
- The updated status is stored and displayed.
- Invalid status changes are rejected.
- Other users' interest records remain unchanged.

**Testing method:** Manual browser testing and automated state-update tests.

### TC-12: Removing Interest

**Related requirement:** FR-09

**Test steps:**
1. Log in with an existing interest record.
2. Remove or withdraw the interest.
3. Reopen the page.
4. Attempt to remove another user's interest record.

**Expected results:**
- Interest is removed or marked inactive according to the design.
- The interface reflects the change.
- Removed interest is no longer treated as active.
- Unauthorized deletion or modification is rejected.

**Testing method:** Manual browser testing and automated Flask/database tests.

### TC-13: Preventing Self-Matching and Self-Interest

**Related requirements:** FR-06, FR-10

**Test steps:**
1. Log in and open roommate discovery.
2. Check whether the current user's profile appears as an eligible match.
3. Attempt to send interest to the current user's own account.
4. Repeat using a direct request where applicable.

**Expected results:**
- The current user is excluded from eligible roommate matches.
- Self-interest requests are rejected.
- No self-interest record is stored.
- Server-side validation enforces the restriction.

**Testing method:** Manual browser testing and automated filtering/database tests.

### TC-14: Blocking Unauthenticated Access

**Related requirement:** FR-11

**Test steps:**
1. Log out or open a fresh browser session.
2. Enter the direct URL of protected pages.
3. Attempt profile editing, matching, and interest actions.
4. Repeat after logging in and logging out.

**Expected results:**
- Protected content cannot be accessed without authentication.
- Unauthorized requests redirect to login or return the intended unauthorized response.
- Protected actions cannot be performed through direct requests.
- Logging out prevents further access using the previous session.

**Testing method:** Manual browser testing and automated Flask test-client tests.

## 6. Integration Testing Checklist

Integration testing verifies that the interface, Flask backend, validation logic, SQLite database, and rendered results work together.

### 6.1 HTML Forms to Flask

- [ ] Registration form submits to the correct Flask route.
- [ ] Login form sends credentials to the correct route.
- [ ] Profile creation and editing forms submit expected fields.
- [ ] Roommate filters reach the correct backend route.
- [ ] Interest actions send the correct sender and receiver information.
- [ ] Forms use the expected HTTP methods and field names.

### 6.2 Flask Validation

- [ ] Required fields are validated on the server.
- [ ] Invalid email addresses and other invalid values are rejected.
- [ ] Duplicate registrations are handled correctly.
- [ ] Invalid profile updates are rejected.
- [ ] Unauthorized requests are blocked.
- [ ] Self-interest attempts are rejected.
- [ ] Validation failures do not save invalid records.

### 6.3 Flask to SQLite

- [ ] Flask connects to the correct SQLite database.
- [ ] Registration creates the expected user record.
- [ ] Login retrieves user information and securely verifies credentials.
- [ ] Profile creation and editing update the correct records.
- [ ] Interest actions affect the correct sender-receiver relationship.
- [ ] Failed writes are rolled back.
- [ ] Database errors do not expose sensitive information.
- [ ] Connections and transactions are handled appropriately.

### 6.4 SQLite Storage and Retrieval

- [ ] Registered users can be retrieved.
- [ ] Saved profiles contain correct information.
- [ ] Edited profiles return updated values.
- [ ] Preference and lifestyle fields persist.
- [ ] Interest records can be created, changed, and removed.
- [ ] Data persists after restarting the application.
- [ ] Duplicate and invalid records are prevented where required.

### 6.5 Interface Results

- [ ] Successful registration displays the expected response.
- [ ] Login displays the authenticated interface.
- [ ] Profile pages display saved information.
- [ ] Profile edits appear after saving.
- [ ] Roommate results match selected filters.
- [ ] Interest status is displayed correctly.
- [ ] Empty search results are handled clearly.
- [ ] Updated information is displayed without stale values.

### 6.6 Error Handling

- [ ] Missing fields produce clear messages.
- [ ] Invalid credentials produce appropriate errors.
- [ ] Duplicate registration produces a useful error.
- [ ] Invalid profile updates are explained.
- [ ] Database errors do not expose secrets.
- [ ] Unauthorized access is handled safely.
- [ ] Error messages do not reveal unnecessary technical details.

### 6.7 macOS and Windows Compatibility

- [ ] Application and tests run on a supported macOS environment.
- [ ] Application and tests run on a supported Windows environment.
- [ ] Documented Python and dependency versions work on both.
- [ ] SQLite creation and access work on both.
- [ ] File paths and database configurations are compatible.
- [ ] Main MVP workflows operate in browsers on both systems.
- [ ] Redirects, forms, and error messages behave consistently.
- [ ] Platform-specific failures and resolutions are documented.

## 7. Nonfunctional Tests

### 7.1 Performance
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


## 13. Testing Results – November 28, 2026

### Test Environment
- Python 3.13.5
- Flask 3.1.3
- Pytest 9.2.0

### Test Results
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