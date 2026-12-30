# Admin Portal Verification Matrix

Date: 2026-12-30
Environment: GitHub Pages + Supabase project iot-ai-consulting
Portal: https://renedieukipoyi58-lang.github.io/iot-ai-consulting/admin.html

## Test rules

- Use synthetic business data only. Do not enter real customer, applicant, financial-account, or sensitive personal information.
- Use a harmless dummy PDF (no personal details) for CV upload tests.
- Never share passwords, OTPs, magic links, session tokens, or signed storage URLs in chat or GitHub.
- Remove synthetic records and the dummy file after the test; verify cleanup.
- A successful GitHub Actions deployment is not evidence that the browser workflow itself passed.

## Test cases

| ID | Area | Procedure | Expected result | Status |
|---|---|---|---|---|
| AUTH-01 | Portal access | Open portal in private/incognito browser session | Login screen appears; no business data visible before authentication | Pending user browser test |
| AUTH-02 | OTP request | Enter authorized owner email and request magic link | Supabase sends one-time sign-in link; unknown email does not create a user | Pending user inbox test |
| AUTH-03 | Redirect | Open email link in same browser session | Redirect returns to GitHub Pages admin portal and loads signed-in profile | Pending user browser test |
| AUTH-04 | Unauthorized role | Use deliberately provisioned test account with role member | Portal signs user out and denies admin access | Pending controlled test account |
| AUTH-05 | Sign out | Select Sign out, then refresh | Login screen appears; protected content is not displayed | Pending user browser test |
| CRUD-01 | Create | Add synthetic client and save | Record appears once in list | **Passed — user confirmed save** |
| CRUD-02 | Read | Return to list, locate and open the saved record; refresh persistence still to be checked | Record opens and saved values are visible | **Partially passed — user located and opened record; refresh not confirmed** |
| CRUD-03 | Update | Change synthetic record and save | Updated values appear; no duplicate is created | **Passed — user confirmed save** |
| CRUD-04 | Delete | Delete synthetic record after confirmation | Record disappears; no-row mutation is reported as failure | **Passed — user confirmed record disappeared** |
| CV-01 | Upload | Create synthetic contractor with dummy PDF under 10 MB | Upload succeeds; object remains private; storage path is recorded | Pending |
| CV-02 | Download | Select Download CV | Temporary signed download works for authorized admin | Pending |
| CV-03 | Replace | Upload second dummy PDF to same synthetic contractor | Row points to new object; old object removed or cleanup warning shown | Pending |
| CV-04 | Delete | Delete synthetic contractor | Row disappears and associated file removed or cleanup warning shown | **Partially passed — user confirmed contractor record deleted; associated storage-object cleanup not independently verified** |
| CV-05 | Deny | Request CV as unauthenticated or non-admin user | Storage policy denies access | Pending controlled negative test |
| DATA-01 | Relationships | Add synthetic project, invoice, and activity linked to synthetic client/project | Relationship fields save correctly; displayed IDs/labels verified | **Partially tested — project CRUD and detail view passed; relationship behavior and invoice/activity links pending** |
| SEC-01 | Anonymous API | Request business tables without user session | No business rows readable or writable | SQL grants verified; HTTP test pending |
| SEC-02 | RLS | Attempt business-table DML as normal authenticated member | RLS denies operation | Policy inspection verified; live request test pending |

## Current verified facts

- All seven public business tables have RLS enabled.
- Anonymous role has no direct table privileges on those seven tables.
- Authenticated retains SELECT/INSERT/UPDATE/DELETE on business record tables; RLS remains the authorization gate.
- Profiles table is SELECT-only for authenticated clients; private auth trigger creates default profiles.
- Authenticated TRUNCATE, REFERENCES, and TRIGGER privileges were revoked from all seven tables.
- Private CV bucket accepts PDF, DOC, and DOCX and is limited to 10 MiB.
- Storage object access is restricted by an authenticated-admin policy.
- Admin code includes short-lived signed CV download links and replacement/deletion cleanup attempts.
- GitHub Pages deployment run 52780434726 completed successfully and includes contractor CV code.

## Known gaps / manual configuration

- Supabase Security Issues reports leaked-password protection disabled. Supabase documentation says this HaveIBeenPwned check is available on Pro plan and above. Confirm plan eligibility and enable it in Authentication password-security settings if available.
- Confirm Auth Site URL and redirect allow-list include:
  - https://renedieukipoyi58-lang.github.io/iot-ai-consulting
  - https://renedieukipoyi58-lang.github.io/iot-ai-consulting/admin.html
- Owner and admin currently have equivalent business-table permissions. Decide a role matrix before inviting additional staff.
- Browser-based tests remain pending until actually performed. Do not mark a test passed based on code inspection alone.

## Sign-off criteria

Phase 1 admin portal verification is complete only after all applicable AUTH, CRUD, CV, DATA, and SEC tests pass, failures are fixed and retested, synthetic records/files are removed, and evidence is recorded here and in the main development log.


## Client and project detail views — added 2026-12-30

- User identified that client and project names were not clickable in their lists.
- Code change committed in `admin.html` (commit `a7424db03f33101e63f47276493f654c4967d9ba`): names now open a read-only detail view with available fields and Close/Edit/Delete actions; project details resolve the client name when available.
- **Status: Awaiting deployment and user browser verification.** Do not mark as passed until verified on the published admin portal.


## Detail-view navigation verification — 2026-12-30

| ID | Area | Procedure | Expected result | Status |
|---|---|---|---|---|
| VIEW-01 | Client detail | Click synthetic client name in Clients list | Correct client detail view opens | **Passed — user confirmed clickable client name opens details** |
| VIEW-02 | Project detail | Click synthetic project name in Projects list | Correct project detail view opens | **Passed — user confirmed Bluegrass Industrial Monitoring Pilot detail view opened** |
| VIEW-03 | Detail actions | Use Edit record and Delete from detail view | Edit opens the correct record; delete removes only the selected record | **Partially passed — project Edit and Delete passed (user-reported); client detail actions pending** |


## Contractors module interactive tests — 2026-12-30

| ID | Area | Procedure | Expected result | Status |
|---|---|---|---|---|
| CONT-01 | Create contractor | Add a synthetic contractor without a CV | Record saves and appears in Contractors list | **Passed — user confirmed save for Alex Morgan test record** |
| CV-01 | Upload | Attach a harmless dummy PDF under 10 MB to synthetic contractor | Upload succeeds; object remains private; storage path is recorded | **Passed — user confirmed dummy PDF upload and save; storage privacy/path not independently inspected** |
| CV-02 | Download | Select Download CV | Temporary signed download works for authorized admin | Pending |
| CV-03 | Replace | Upload a second dummy PDF to the same synthetic contractor | Row points to new object; old object removed or cleanup warning shown | **Partially passed — user confirmed second dummy PDF save; old-object cleanup and stored path not independently verified** |
| CV-04 | Delete | Delete synthetic contractor | Row disappears and associated file removed or cleanup warning shown | Pending |


## Contractor usability fixes — 2026-12-30

- User reported contractor names were not clickable and CV download did not work.
- Code correction: contractor full names now open the shared detail view, and the detail view includes CV status plus a Download CV action when a CV is stored.
- Code correction: signed CV download now navigates the current tab to the signed URL, avoiding a new-tab popup initiated after an asynchronous request.
- **Status: code committed; Pages deployment and browser retest pending.**
- CV-02 remains pending until the user confirms the dummy PDF downloads.


## Contractor detail and download browser retest — 2026-12-30

| ID | Area | Procedure | Expected result | Status |
|---|---|---|---|---|
| CONT-DETAIL | Contractor detail | Click synthetic Alex Morgan applicant name in Contractors list | Correct contractor detail view opens | **Passed — user confirmed after successful Pages deployment** |
| CV-02 | Download | Select Download CV for the synthetic contractor | Temporary signed download works for authorized admin | **Passed — user confirmed dummy file downloaded successfully** |
| CV-03 | Replace | Upload a second dummy PDF to the same synthetic contractor | Row points to new object; old object removed or cleanup warning shown | Pending |
| CV-04 | Delete | Delete synthetic contractor | Row disappears and associated file removed or cleanup warning shown | Pending |
| CV-05 | Deny | Attempt CV access without an authorized admin session | Storage policy denies access | Pending controlled negative test |

The contractor name/detail and CV download fixes are now browser-verified by user report on the published site. Deployment success alone was not used as test evidence. Storage privacy, signed-link expiry, replacement/deletion cleanup and unauthorized denial remain unverified.


### CV replacement browser test update — 2026-12-30
- **CV-03 upload/save: PASS (user-reported).** User uploaded a second harmless dummy PDF to the synthetic Alex Morgan contractor record and confirmed the save succeeded.
- **Cleanup verification: Pending.** The user has not yet confirmed whether the previous storage object was removed or whether a cleanup warning appeared. Do not treat the full CV-03 acceptance criterion as passed until this is checked.

- User reported that no warning or error appeared after saving the replacement CV. This does not independently prove old-object deletion; cleanup verification remains pending.


### Contractor deletion browser test update — 2026-12-30
- **Contractor record deletion: PASS (user-reported).** User confirmed successful deletion of the synthetic Alex Morgan record.
- **Associated CV cleanup: Pending.** The browser confirmation does not establish that the old and replacement CV objects were removed from private Storage. Verify object cleanup before marking CV-04 fully passed.


## Invoices module initial test — 2026-12-30

| ID | Area | Procedure | Expected result | Status |
|---|---|---|---|---|
| INV-01 | Create invoice | Save a synthetic draft invoice | Invoice appears in list | **Passed — user confirmed save** |
| INV-02 | Read/detail | Click invoice number in list | Invoice detail view opens with invoice fields and readable related client/project names where available | **Failed — user reports invoice number is not clickable; Edit action works. Code correction committed; deployment and retest pending** |
| INV-03 | Update invoice | Edit synthetic invoice and save | Updated values persist without duplicate | Pending |
| INV-04 | Delete invoice | Delete synthetic invoice | Record disappears | Pending |



### Invoice browser test update — 2026-12-30
- **INV-02 Read/detail: PASS (user-reported).** User confirmed clicking the synthetic invoice number opens the invoice detail view.
- **INV-03 Update: PASS (user-reported).** User changed the invoice description to `Updated synthetic invoice — edit functionality verification.` and confirmed the save succeeded.
- **INV-04 Delete: Pending.** Next, delete only the synthetic test invoice and confirm it disappears from the list.
- Refresh persistence and client/project relationship behavior remain unverified.


### Invoice deletion browser test update — 2026-12-30
- **INV-04 Delete: PASS (user-reported).** User confirmed the synthetic invoice `TEST-2026-001` was deleted successfully.
- INV-01 create, INV-02 detail/read, INV-03 update and INV-04 delete are now all user-confirmed for the synthetic invoice workflow.
- Refresh persistence and client/project relationship behavior remain unverified. No real financial records were used.


## Expenses module interactive tests — 2026-12-30

| ID | Area | Procedure | Expected result | Status |
|---|---|---|---|---|
| EXP-01 | Create expense | Save a synthetic expense | Expense appears in list | **Passed — user confirmed save** |
| EXP-02 | Read/detail | Click the expense vendor name in the list | Expense detail view opens and shows vendor, category, amount, date and notes | **Failed — user reported vendor name is not clickable; code fix committed, deployment and browser retest pending** |
| EXP-03 | Update expense | Edit the synthetic expense and save | Updated values persist without duplicate | Pending |
| EXP-04 | Delete expense | Delete only the synthetic expense | Record disappears | Pending |

The EXP-02 code correction adds expense vendor names to the shared detail-link condition and improves labels for expense-specific fields. Commit: `fba350a0af5c2a24e0173f3cb82e737e3ad72b1e`. Browser verification is still required after deployment. Use synthetic records only.


### Expenses browser test update — 2026-12-30
- **EXP-02 Read/detail: PASS (user-reported).** User confirmed the synthetic expense vendor name **Bluegrass Industrial Test Supplies LLC** opens its detail view on the published portal after refresh.
- **EXP-03 Update: PASS (user-reported).** User changed the description to `Updated synthetic expense — edit functionality verification.` and confirmed the save succeeded.
- **EXP-04 Delete: Pending.** Delete only the synthetic expense and confirm it disappears from the list.
- EXP-01 create, EXP-02 detail/read and EXP-03 update are user-confirmed. Refresh persistence remains unverified; no real expense records were used.


### Expenses deletion browser test update — 2026-12-30
- **EXP-04 Delete: PASS (user-reported).** User confirmed the synthetic expense **Bluegrass Industrial Test Expense** disappeared from the Expenses list after deletion.
- EXP-01 create, EXP-02 detail/read, EXP-03 update and EXP-04 delete are now all user-confirmed for the synthetic expense workflow.
- Refresh persistence remains unverified. The test expense has been removed; no real expense records were used.


## Follow-ups (activities)
| Test ID | Test | Result | Evidence / notes |
|---|---|---|---|
| FUP-01 | Create synthetic follow-up | PASS (user-reported) | User confirmed save successful. |
| FUP-02 | Open follow-up details by clicking subject | PASS (user-reported) | User confirmed subject is now clickable and detail view opens after deployment. Fix commit `1c0d5991c2ecf3f5e75f764255f47e24c2f660c1`. |
| FUP-03 | Edit follow-up | PASS (user-reported) | User confirmed updated Details text saved successfully. |
| FUP-04 | Delete synthetic follow-up | PASS (user-reported) | User confirmed deletion succeeded; synthetic record removed. |


## Client refresh persistence — 2026-12-30
| Test ID | Test | Result | Evidence / notes |
|---|---|---|---|
| PERSIST-CLIENT-01 | Create synthetic client, refresh dashboard, reopen Clients | **PASS (user-reported)** | User confirmed `Persistence Test LLC` remained visible after refreshing the page. Sign-out/sign-in and cross-browser persistence are not yet tested. |

The synthetic client is retained temporarily for further persistence checks; remove it after testing. No real customer data was used.


## Project refresh persistence — 2026-12-30
| Test ID | Test | Result | Evidence / notes |
|---|---|---|---|
| PERSIST-PROJECT-01 | Create synthetic project, refresh dashboard, reopen Projects | **PASS (user-reported)** | User confirmed `Persistence Test Project` remained visible after refreshing the page. Sign-out/sign-in and cross-browser persistence are not yet tested. |

The synthetic project is retained temporarily for further persistence checks; remove it after testing. No real project data was used.


## Contractor refresh persistence — 2026-12-30
| Test ID | Test | Result | Evidence / notes |
|---|---|---|---|
| PERSIST-CONTRACTOR-01 | Create synthetic contractor, refresh dashboard, reopen Contractors | **PASS (user-reported)** | User confirmed `Persistence Test Applicant` remained visible after refreshing the page. CV storage, sign-out/sign-in and cross-browser persistence are not tested by this case. |

The synthetic contractor is retained temporarily for further persistence checks; remove it after testing. No real applicant data was used.


## Invoice refresh persistence — 2026-12-30
| Test ID | Test | Result | Evidence / notes |
|---|---|---|---|
| PERSIST-INVOICE-01 | Create synthetic invoice, refresh dashboard, reopen Invoices | **PASS (user-reported)** | User confirmed `PERSIST-2026-001` remained visible after refreshing the page. Sign-out/sign-in, cross-browser persistence and linked-record behavior are not tested. |

The synthetic invoice is retained temporarily for further persistence checks; remove it after testing. No real financial data was used.


## Expense refresh persistence — 2026-12-30
| Test ID | Test | Result | Evidence / notes |
|---|---|---|---|
| PERSIST-EXPENSE-01 | Create synthetic expense, refresh dashboard, reopen Expenses | **PASS (user-reported)** | User confirmed `Persistence Test Expense` remained visible after refreshing the page. Sign-out/sign-in, cross-browser persistence and linked-record behavior are not tested. |

The synthetic expense is retained temporarily for further persistence checks; remove it after testing. No real expense data was used.


## Follow-up refresh persistence — 2026-12-30
| Test ID | Test | Result | Evidence / notes |
|---|---|---|---|
| PERSIST-FOLLOWUP-01 | Create synthetic follow-up, refresh dashboard, reopen Follow-ups | **PASS (user-reported)** | User confirmed **Persistence Test Follow-up** remained visible after refreshing the page. Sign-out/sign-in, cross-browser persistence and linked-record behavior are not tested. |

The synthetic follow-up is retained temporarily for further persistence checks; remove it after testing. No real customer data was used.


## Client sign-out/sign-in persistence — 2026-12-30
| Test ID | Test | Result | Evidence / notes |
|---|---|---|---|
| PERSIST-AUTH-CLIENT-01 | Sign out, sign in again, reopen Clients | **PASS (user-reported)** | User confirmed Persistence Test LLC remained visible after signing back in. This does not test other modules, cross-browser access, or unauthorized-role denial. |

The synthetic client is retained temporarily for further tests; remove it after testing. No real customer data was used.


## Project sign-out/sign-in persistence — 2026-12-30
| Test ID | Test | Result | Evidence / notes |
|---|---|---|---|
| PERSIST-AUTH-PROJECT-01 | Sign out, sign in again, reopen Projects | **PASS (user-reported)** | User confirmed Persistence Test Project remained visible after signing back in. This does not test other modules, cross-browser access, or unauthorized-role denial. |

The synthetic project is retained temporarily for further tests; remove it after testing. No real project data was used.


## Contractor sign-out/sign-in persistence — 2026-12-30
| Test ID | Test | Result | Evidence / notes |
|---|---|---|---|
| PERSIST-AUTH-CONTRACTOR-01 | Sign out, sign in again, reopen Contractors | **PASS (user-reported)** | User confirmed Persistence Test Applicant remained visible after signing back in. CV access, cross-browser access, and unauthorized-role denial are not tested. |

The synthetic contractor is retained temporarily for further tests; remove it after testing. No real applicant data was used.


## Invoice sign-out/sign-in persistence — 2026-12-30
| Test ID | Test | Result | Evidence / notes |
|---|---|---|---|
| PERSIST-AUTH-INVOICE-01 | Sign out, sign in again, reopen Invoices | **PASS (user-reported)** | User confirmed PERSIST-2026-001 remained visible after signing back in. This does not test payment processing, cross-browser access, or linked-record behavior. |

The synthetic invoice is retained temporarily for further tests; remove it after testing. No real financial data was used.


## Expense sign-out/sign-in persistence — 2026-12-30
| Test ID | Test | Result | Evidence / notes |
|---|---|---|---|
| PERSIST-AUTH-EXPENSE-01 | Sign out, sign in again, reopen Expenses | **PASS (user-reported)** | User confirmed Persistence Test Expense remained visible after signing back in. This does not test accounting integration, cross-browser access, or linked-record behavior. |

The synthetic expense is retained temporarily for further tests; remove it after testing. No real expense data was used.


## Follow-up sign-out/sign-in persistence — 2026-12-30
| Test ID | Test | Result | Evidence / notes |
|---|---|---|---|
| PERSIST-AUTH-FOLLOWUP-01 | Sign out, sign in again, reopen Follow-ups | **PASS (user-reported)** | User confirmed Persistence Test Follow-up remained visible after signing back in. This does not test cross-browser access, linked-record behavior, or unauthorized-role denial. |

The synthetic follow-up is retained temporarily for further tests; remove it after testing. No real customer data was used.


## Client relationship checks — 2026-12-30
| Test ID | Relationship / action | Result | Evidence / notes |
|---|---|---|---|
| REL-PROJECT-CLIENT-01 | Open `Persistence Test Project` and verify linked client | **PASS (user-reported)** | User confirmed `Persistence Test LLC` is visible in the project detail view. |
| REL-INVOICE-CLIENT-01 | Open `PERSIST-2026-001` and verify client is visible/selectable | **PASS (user-reported)** | User confirmed `Persistence Test LLC` can be seen/selected in the invoice. |

These are UI-level checks using synthetic records; database integrity and broader relationship workflows remain to be tested.


### Relationship test results — 2026-12-30
- Invoice → Client (`PERSIST-2026-001` → `Persistence Test LLC`): PASS (user-confirmed).
- Invoice → Project (`PERSIST-2026-001` → `Persistence Test Project`): PASS (user-confirmed).
- Project → Invoice reverse visibility: pending user confirmation.

- Project → Invoice (`Persistence Test Project` → `PERSIST-2026-001`): PASS (user-confirmed). Invoice ↔ Project relationship is confirmed bidirectionally.


### Follow-up relationship checks — 2026-12-30
- Follow-up → Client (`Persistence Test Follow-up` → `Persistence Test LLC`): PASS (user-confirmed).
- Follow-up → Project (`Persistence Test Follow-up` → `Persistence Test Project`): PASS (user-confirmed).
- Reverse visibility from client/project details: pending.

- Client → Project (`Persistence Test LLC` → `Persistence Test Project`): PASS (user-confirmed). Client ↔ Project relationship confirmed bidirectionally.

- Client → Invoice (`Persistence Test LLC` → `PERSIST-2026-001`): PASS (user-confirmed). Client ↔ Invoice relationship confirmed bidirectionally.

- Client → Follow-up (`Persistence Test LLC` → `Persistence Test Follow-up`): PASS (user-confirmed). Client ↔ Follow-up relationship confirmed bidirectionally.

- Project → Follow-up (`Persistence Test Project` → `Persistence Test Follow-up`): PASS (user-confirmed). Project ↔ Follow-up relationship confirmed bidirectionally.

- Contractor persistence reconfirmed: `Persistence Test Applicant` remains visible after sign-out/sign-in (user-confirmed).


### Synthetic QA record cleanup — 2026-12-30
- `Persistence Test Applicant` — deleted successfully (user-confirmed).
- Pending cleanup: `Persistence Test LLC`, `Persistence Test Project`, `PERSIST-2026-001`, `Persistence Test Expense`, `Persistence Test Follow-up`.

- `Persistence Test LLC` — deleted successfully (user-confirmed).
- Remaining cleanup: `Persistence Test Project`, `PERSIST-2026-001`, `Persistence Test Expense`, `Persistence Test Follow-up`.

- `Persistence Test Project` — deleted successfully (user-confirmed).
- Remaining cleanup: `PERSIST-2026-001`, `Persistence Test Expense`, `Persistence Test Follow-up`.

- `PERSIST-2026-001` — deleted successfully (user-confirmed).
- Remaining cleanup: `Persistence Test Expense`, `Persistence Test Follow-up`.

- `Persistence Test Expense` — deleted successfully (user-confirmed).
- Remaining cleanup: `Persistence Test Follow-up`.

- `Persistence Test Follow-up` — deleted successfully (user-confirmed).
- Cleanup status: all six temporary persistence records have been reported deleted by the user: `Persistence Test LLC`, `Persistence Test Project`, `Persistence Test Applicant`, `PERSIST-2026-001`, `Persistence Test Expense`, and `Persistence Test Follow-up`. Database-wide absence was not independently queried.


### Security/access-control review — initial checks (2026-12-30)
- RLS enabled on all seven business tables.
- Business tables (`activities`, `clients`, `contractors`, `expenses`, `invoices`, `projects`) use authenticated policies gated by `private.is_admin()` for reads and writes.
- Profiles SELECT policy permits a user to read their own profile or an admin to read all profiles; authenticated profile writes are not granted.
- `private.is_admin()` is SECURITY DEFINER, in private schema, with empty search_path.
- Private CV bucket `private-business-files` has `public=false`; its `storage.objects` policy requires authenticated admin status for all operations.
- Catalog shows anon grants on `storage.objects` but no anon RLS policy; negative API test is still required. No permission changes made.
- Current profile role count: one owner, zero member accounts. Member-vs-admin database and CV access tests are BLOCKED pending a separate test-member account.
- Supabase security advisor: one warning, leaked-password protection disabled. No other security issues returned.
- Review was read-only; no production settings or data were modified.
