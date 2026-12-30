# IoT AI Consulting — Project Status & Development Log

**Repository:** https://github.com/renedieukipoyi58-lang/iot-ai-consulting  
**Public site:** https://renedieukipoyi58-lang.github.io/iot-ai-consulting/  
**Admin portal:** https://renedieukipoyi58-lang.github.io/iot-ai-consulting/admin.html  
**Solutions showcase:** https://renedieukipoyi58-lang.github.io/iot-ai-consulting/solutions.html  
**Supabase project:** iot-ai-consulting (`vaxdchvbebuqkegbsgnk`)  
**Status date:** 2026-12-30

> This is a living record. Update it at every meaningful implementation, test, deployment, or decision. Never record secrets, passwords, service-role keys, customer PHI, or private customer data here.

## Executive status

The public website, animated homepage data orbit, industry showcase, and six simulated product demonstrations are present in the repository. The simulations are illustrative only; they are not connected to live industrial systems and must not be represented as deployed customer products.

The admin portal is implemented as a static web page using Supabase Auth and the Supabase JavaScript client. Its end-to-end user workflows and authorization boundaries still require verification before operational use.

## Existing product portfolio

1. **AssetPulse** — equipment condition, asset monitoring, maintenance signals.
2. **SafeSite 360** — safety, inspections, incidents, environmental workflows.
3. **FlowCommand** — logistics, fleet, port and operational flow visibility.
4. **DocuMind AI** — document intake, classification, extraction and human review.
5. **EnergySight** — energy analytics, anomaly investigation and efficiency visibility.
6. **InsightWorks** — enterprise analytics, reporting and decision support.

## Initial baseline audit — 2026-12-30

### Repository inspection
- `index.html`, `solutions.html`, and `admin.html` exist on the default branch.
- `README.md` documents the GitHub Pages and Supabase setup.
- The solutions page contains a Product Simulation Lab for the six products.
- The admin portal includes navigation for overview, clients, projects, contractors, invoices, expenses and follow-ups.
- The admin portal code uses a publishable Supabase key in the browser. No service-role key should ever be added to browser code or this repository.

### Supabase schema inventory
Seven public tables were returned by the Supabase schema inventory:
- `profiles`
- `clients`
- `projects`
- `contractors`
- `invoices`
- `expenses`
- `activities`

RLS was reported enabled on all seven tables. The inventory reported one profile row and zero rows in each business-record table at the time of inspection. This is a row-count snapshot, not a statement about business activity outside the database.

### Supabase advisor findings
The project health/security checks completed and returned:
- **Warning:** leaked-password protection is disabled. Remediation: review and enable Supabase Auth leaked-password protection in the Auth security settings.
- **Performance info:** three foreign keys lack covering indexes:
  - `activities.created_by`
  - `activities.project_id`
  - `invoices.project_id`
- **Performance info:** five indexes were reported unused. Do not remove them based only on this finding; verify expected query paths and usage over a representative workload first.

No claim of a complete security audit, regulatory compliance, or production readiness is made by this initial check.

## Work plan and acceptance criteria

### Phase 1 — Admin portal and backend verification
- Inspect every admin page, form, CRUD path, relationship lookup, and error state.
- Inspect RLS policies, grants, storage policies, triggers, and authorization helper functions.
- Verify owner/admin/member permissions using safe test identities or non-production test data.
- Verify login redirect, sign-out, expired session handling, and unauthorized access denial.
- Verify private contractor-file storage access and upload restrictions.
- Test create/read/update/delete workflows using synthetic records only; clean up test records.
- Record all test cases, outcomes, defects and evidence. Do not claim a workflow is verified until it has actually been exercised.

### Phase 2 — Public intake workflows
- Connect consultation enquiries and contractor applications to approved backend workflows.
- Validate and rate-limit submissions; protect against spam and abuse.
- Define retention, access, notification and deletion procedures.
- Do not collect sensitive personal, financial, health, or confidential business information through unverified forms.

### Phase 3 — Website/domain quality
- Verify navigation, accessibility, mobile layout, contact paths and all simulations.
- Configure the chosen custom domain only after ownership/DNS details are available.
- Verify HTTPS and canonical domain behavior after DNS propagation.

### Phase 4 — Shared product platform
- Define product architecture, tenancy boundaries, identity/access model, event/data ingestion, auditability, observability, backups, deployment environments and integration contracts.
- Separate development, test and production environments.
- Use synthetic data for demos and initial testing. No live customer system integrations without explicit authorization and security review.

### Phase 5 — Product MVP sequence
1. AssetPulse
2. FlowCommand
3. SafeSite 360
4. EnergySight
5. DocuMind AI
6. InsightWorks

Each product requires a product requirements document, user journeys, data model, threat/security review, implementation plan, test plan, deployment runbook, operating documentation and release notes.

## Engineering rules
- Every meaningful code or schema change must be committed to this repository with a clear commit message.
- Update this log with commit SHA, changed files, verification evidence, deployment result and remaining risks.
- Never store secrets or private customer data in Git.
- Use least privilege and fail closed on authorization errors.
- Do not use real client or operational data in demos.
- Do not claim HIPAA, SOC 2, ISO, or other certification/compliance without independent evidence and appropriate scope.
- Do not claim a deployment succeeded until the relevant GitHub Actions run is confirmed successful.
- A website simulation is not a production product.

## Current next actions
1. Complete read-only review of RLS policies, grants, storage policies and auth configuration.
2. Inspect the full admin portal CRUD code and identify defects.
3. Build a test matrix and safely verify admin workflows.
4. Resolve confirmed security findings and document before/after verification.
5. Continue through the phases above, recording every step here.


## Additional access-control inspection — 2026-12-30

### RLS policy review
- Business tables (`activities`, `clients`, `contractors`, `expenses`, `invoices`, `projects`) each have an authenticated-role `ALL` policy using `private.is_admin()` for both `USING` and `WITH CHECK`.
- `profiles` has a SELECT policy allowing a user to read their own profile or an administrator to read all profiles.
- Storage objects have an authenticated-role policy limited to the `private-business-files` bucket and `private.is_admin()`.
- The `private.is_admin()` helper is SECURITY DEFINER, is in the non-exposed `private` schema, pins `search_path` to empty, and checks `auth.uid()` against `profiles.role IN ('owner','admin')`. This is a constrained pattern; keep its body and schema protections under review.

### Grants review
- The `anon` role currently has broad table-level SQL privileges on the public business tables (including SELECT/INSERT/UPDATE/DELETE and other table privileges).
- RLS policies currently target `authenticated`, so the anonymous role does not match those business-table policies. Nevertheless, anonymous table grants are broader than needed and should be revoked as defense in depth, after confirming no anonymous workflow depends on them.
- This is a configuration finding, not evidence of unauthorized data access.

### Trigger review
- No triggers were returned for tables in the `public` schema. The documented profile-creation trigger is expected to be attached to `auth.users`; this must be checked separately before relying on the README description.

### Current risk / action
- Do not connect public intake forms to these tables until their intended anonymous submission design is implemented with a dedicated, narrow, validated workflow (for example, a controlled Edge Function or a dedicated intake table/policy).
- Next: verify the auth-user profile trigger, storage bucket configuration, Auth settings, and full admin CRUD paths. Then implement and test least-privilege changes with a documented rollback path.


### Auth trigger and private file bucket review — 2026-12-30
- Confirmed an AFTER INSERT trigger on `auth.users`: `on_business_auth_user_created` calls `private.handle_new_business_user()`.
- The trigger function is SECURITY DEFINER, resides in `private`, pins `search_path` to empty, and inserts a new profile with the fixed default role `member`. User metadata is used only to populate the display name, not to grant authorization.
- Confirmed `private-business-files` is a private bucket, with a 10 MiB file-size limit and PDF, DOC and DOCX MIME types allowed.
- Storage object policy is limited to authenticated owner/admin users via `private.is_admin()`.

### Phase 1 verification boundary
The database policy, trigger and bucket configuration have been inspected read-only. This does not yet prove interactive sign-in, CRUD, file upload/download, or role separation in a real browser session. Those require controlled test identities and interactive testing. No production data was inserted or changed during this inspection.


## Admin portal source review — 2026-12-30

Reviewed `admin.html` from the current `main` branch (blob SHA: `bed54f43cfc2351e6ca0f55cf62c564c09de5719`). This was a static source review; no browser session or live CRUD transaction was executed.

### Confirmed implementation
- Uses Supabase JS v2.89.0 with a publishable client key; no service-role key is present in the page.
- Login uses email OTP/magic-link sign-in with `shouldCreateUser: false` and an explicit GitHub Pages redirect.
- After session detection, the page reads the signed-in user's profile and permits only `owner` or `admin` roles into the portal.
- Admin sections cover clients, projects, contractors, invoices, expenses and activities/follow-ups.
- CRUD calls are made through the Supabase client and therefore depend on database RLS policies for enforcement.
- Contractor CV uploads target the private `private-business-files` bucket and apply a client-side 10 MiB and extension check. Server-side bucket restrictions remain the actual enforcement boundary.
- The dashboard explicitly labels financial figures as manually entered records, not bank/payment-processor data.

### Defects and hardening work identified
1. **CV file lifecycle is incomplete.** The UI uploads a new CV and stores its object path, but there is no download/open action. Replacing a CV does not remove the previous object, and deleting a contractor does not remove its stored CV. Failed database writes after successful upload can also leave orphaned objects. Implement safe signed downloads and controlled cleanup with failure handling.
2. **Client-side file checks are not sufficient by themselves.** Preserve the private bucket and server-side MIME/size restrictions; consider stronger content validation and a safe download flow before accepting real applicant documents.
3. **Delete operations are permanent from the UI.** The current confirmation is a generic browser confirm. Add clearer entity-specific confirmation and evaluate soft-delete/archive semantics before business records are used operationally.
4. **Role model is coarse.** Both `owner` and `admin` receive the same portal access and the same broad table policies. Define separate permissions before inviting staff; do not assume the UI alone enforces roles.
5. **Relationship fields are hard to interpret.** Project/client references are displayed as truncated UUIDs in tables. Resolve these to names for usability and add explicit relationship validation/error messages.
6. **Validation and operational feedback need improvement.** Add server-backed validation, date/amount constraints, duplicate handling, and accessible inline errors instead of relying primarily on browser alerts.
7. **No interactive test evidence yet.** Static inspection cannot establish OTP delivery/redirect, session persistence, RLS denial for unauthorized users, CRUD success, file upload/download, or mobile usability.

### Workflow/deployment evidence
- Latest documentation commit workflow run `52779397802` completed successfully.
- The homepage deployment run `52777676330` completed successfully.
- An earlier run `52777489254` failed, but a subsequent deployment for the same homepage commit succeeded. The latest successful documentation run does not itself prove a new website deployment was needed or performed.

### Supabase change-awareness check
Reviewed current Supabase December 2026 changelog results. The Dec 2 Storage signed-URL token change requires an expiry claim when generating tokens manually; use the supported Supabase client signed-URL API rather than hand-building tokens. The CLI v3 change affects CLI workflows (local by default and explicit hosted confirmation) but does not itself change this hosted project's database. Sources: https://supabase.com/changelog?tags=storage and https://supabase.com/changelog/supabase-cli-v3.

### Phase 1 next implementation sequence
1. Inspect current Auth URL/redirect configuration and leaked-password protection status.
2. Verify grants and policy dependencies before any anonymous privilege revocation; preserve any deliberate public intake path.
3. Define and implement contractor CV download/replacement/deletion lifecycle.
4. Add explicit role matrix and safe archive/delete behavior.
5. Run interactive tests using controlled test accounts and synthetic records only; record each result and remove test records/files afterward.
6. Re-run security advisors and verify every implemented change. Do not describe the portal as production-ready until these tests pass.


## Anonymous table privilege hardening — 2026-12-30

### Change applied
- Applied Supabase migration `revoke_anon_business_table_access` to revoke all direct table privileges from the `anon` role on `profiles`, `clients`, `projects`, `contractors`, `invoices`, `expenses`, and `activities`.
- Rationale: the public website's enquiry and contractor forms are not connected to these tables; the admin portal uses authenticated email OTP. No current anonymous workflow depends on direct access to these business tables.
- The `authenticated` role's existing grants were not changed. Existing RLS policies remain in force. This does not grant additional permissions to authenticated users and does not replace RLS.

### Verification
A post-migration SQL check confirmed for all seven tables:
- `anon_select = false`
- `anon_insert = false`
- `anon_update = false`
- `anon_delete = false`
- `authenticated_select = true`

No business records were inserted, updated or deleted during this change. This verifies table privilege state; it is not a substitute for HTTP-level anonymous request tests or the full RLS test suite.

### Remaining security item
Supabase Security Issues still reports **Leaked Password Protection Disabled**. The connected project tools do not expose the Auth password-security toggle, so this setting was not changed. Enable it in Supabase Dashboard → Authentication → Settings (password security / leaked password protection), then rerun the security checks. Reference: https://supabase.com/docs/guides/auth/password-security#password-strength-and-leaked-password-protection.

### Change boundary
Only the seven table-level grants to `anon` were changed. Default privileges for future tables, authenticated grants, sequence grants, policies, Auth configuration and storage policies were not modified. These require separate review and migration decisions.


## Contractor CV lifecycle improvement — 2026-12-30

### Code change
- Updated `admin.html` to show a CV download action for contractor records with a stored CV.
- CV downloads use Supabase Storage `createSignedUrl` with a 60-second expiry and download disposition; the bucket remains private.
- The contractor edit form now offers a download action for the currently stored CV.
- Replacing a CV uploads to a new unique object path first, updates the contractor row, then attempts to remove the old object. If the database write fails, the newly uploaded object is cleaned up where possible.
- Deleting a contractor now checks that the database row was actually deleted before attempting to remove its CV object.
- Update, insert and delete operations now request the changed row and report a no-row result instead of silently treating a zero-row mutation as success.
- Storage cleanup failures are surfaced to the operator so they can be investigated; the application does not falsely claim the file was removed.

### Security and implementation notes
- The storage policy is an authenticated-role ALL policy restricted to the `private-business-files` bucket and `private.is_admin()`. That supports signed URL creation and object deletion only for users who satisfy the existing admin helper.
- The contractor table includes a nullable `cv_storage_path` field; no schema change was required.
- Signed URLs are temporary bearer links. Treat them as confidential while valid; individual signed links are not individually revocable.
- The owner/admin role model remains intentionally unchanged. Both roles currently share the same database policy. A true role split requires an agreed permission matrix and matching database policies, not only hiding buttons in the browser.

### Verification status
- Supabase JavaScript reference checked for `createSignedUrl`, storage `remove`, and mutation `.select()` behavior.
- Read-only inspection confirmed the bucket is private and its storage policy is restricted to authenticated administrators.
- GitHub Pages workflow for code commit `c12d1953fdfc27eb55c96d87baa2bedac0da76be` was queued at the time of this log entry. Deployment is not yet confirmed.
- No contractor files or business records were modified in this implementation session.
- Interactive browser tests for CV upload, signed download, replacement, delete, and unauthorized denial remain pending. This code change is not yet considered end-to-end verified.

### Next actions
1. Confirm the GitHub Pages workflow result for the CV lifecycle commit.
2. Perform authenticated browser tests using a synthetic contractor record and a dummy document; remove test data afterward.
3. Resolve the role permission matrix and verify role-specific database policies before inviting additional staff.
4. Continue with auth configuration checks, relationship display improvements, form validation and the Phase 1 test matrix.


## Authenticated privilege minimization and deployment confirmation — 2026-12-30

### Additional database hardening
A privilege inventory found that the `authenticated` role had table-level `TRUNCATE`, `REFERENCES`, and `TRIGGER` grants across the seven business tables. RLS does not provide row-level protection for operations such as TRUNCATE, so these grants were not appropriate for the browser admin application.

Applied and verified:
- Revoked `TRUNCATE`, `REFERENCES`, and `TRIGGER` from `authenticated` on profiles, clients, projects, contractors, invoices, expenses, and activities.
- Further restricted `profiles` to authenticated SELECT only; client-side profile INSERT, UPDATE, and DELETE are not part of the current portal workflow. The existing private SECURITY DEFINER auth trigger remains responsible for creating a default member profile.
- Re-queried `information_schema.role_table_grants`: authenticated retains SELECT, INSERT, UPDATE and DELETE on business record tables, while profiles has SELECT only. The `anon` role has no direct table grants on the seven tables.
- Existing RLS policies remain the authorization gate for business-table DML. No rows or business records were changed.

### Deployment confirmation
- GitHub Pages workflow run `52780434726` completed successfully for documentation commit `d222f94c691436663a7a1c03e861587d84f6106f`.
- That commit was created after the contractor CV code commit and deploys the current repository contents, including the CV lifecycle changes in `admin.html`.
- A prior workflow run failed during GitHub Pages artifact retrieval even though the artifact upload step succeeded. The later successful run is the deployment confirmation; the cancelled earlier run is not treated as a deployment failure.

### Role permissions — current state and decision
- Current application and database authorization treat `owner` and `admin` as equivalent for business-table access.
- The portal currently has no separate staff-management interface. A safer role split requires a business-approved matrix (for example, whether administrators may view financial records, delete records, or manage contractors) and matching RLS/storage policies.
- No role was silently downgraded and no policy was loosened. Role separation remains a design decision before inviting staff.

### Remaining security warning
- Supabase Security Issues continues to report `auth_leaked_password_protection` as a warning.
- Supabase documentation says the HaveIBeenPwned leaked-password check is available on Pro plan and above. The project plan entitlement has not been confirmed through the available project tools, and no Auth setting was changed.
- Reference: https://supabase.com/docs/guides/auth/password-security#password-strength-and-leaked-password-protection.

### Test boundary
- Successful GitHub Pages deployment confirms publication, not interactive behavior.
- Login, OTP redirect, role denial, CRUD, signed CV download, replacement, and cleanup still require browser-based verification with synthetic records and a dummy CV.
- No test records, CVs, or customer information were created or modified in this step.


## Admin portal test plan and current handoff — 2026-12-30

- Added a controlled verification matrix at docs/ADMIN_PORTAL_TEST_MATRIX.md (commit 280b7203384176a8d1b33863013941b0e5e059fe).
- The matrix separates verified database/deployment facts from pending interactive tests. It covers OTP sign-in/redirect/sign-out, role denial, CRUD, CV upload/download/replacement/deletion, relationship fields, anonymous denial and RLS denial.
- Tests require synthetic records and a harmless dummy PDF only. No live customer or applicant data should be used.
- Current owner/admin roles remain equivalent for business data. No permission split has been implemented pending an explicit role matrix.
- Auth leaked-password protection remains an outstanding dashboard/plan-dependent setting. Current Supabase security issue still reports it disabled.
- Deployment run 52780434726 succeeded and includes the contractor CV portal changes. The latest documentation-triggered workflow run 52782181553 was still in progress at last check; the earlier successful deployment remains the verified publication of the CV code.
- Browser login and end-to-end tests cannot be completed without the user opening the email magic link and interacting with the portal. Their status remains pending, not passed.


## Interactive admin test results — 2026-12-30

### Authentication and navigation
- User opened the published admin portal and reached the authenticated dashboard after resolving the sign-in redirect issue.
- User confirmed the dashboard navigation is visible, including Overview, Clients, Projects, Contractors, Invoices, Expenses and Follow-ups.
- The user reported the Clients form opened successfully.

### Clients CRUD — synthetic test
A single synthetic client was used: **Bluegrass Industrial Test LLC** (contact: Jordan Smith; example.com email). No real client data was used.

- **Create: PASS (user-reported).** User confirmed the client record saved successfully.
- **Read/open: PASS (user-reported).** User returned to the Clients list, located the saved record and opened it for editing.
- **Update: PASS (user-reported).** User changed the Notes field to the test-update text and confirmed the save succeeded.
- **Delete: PASS (user-reported).** User confirmed the synthetic client disappeared from the Clients list after deletion.

### Scope and remaining verification
- These are user-reported interactive results; no independent browser automation or database read-back was performed by the assistant.
- Client create, open/read, update and delete passed for this one synthetic record in the current session.
- Refresh persistence and negative authorization tests remain outstanding.
- Other modules (Projects, Contractors/CV, Invoices, Expenses and Follow-ups) have not yet been interactively tested.
- Do not treat this partial test as full admin portal sign-off or production readiness.


### Projects module — initial synthetic test (2026-12-30)
- **Create: PASS (user-reported).** User confirmed the synthetic project **Bluegrass Industrial Monitoring Pilot** saved successfully.
- Project open/read, update, delete, relationship behavior and refresh persistence remain untested.
- No real client or operational data was used. The previously created synthetic client had already been deleted, so no client relationship is claimed.


## Client and project detail-view improvement — 2026-12-30

### User-reported usability gap
During interactive testing, the user reported that client and project names in their respective lists were not clickable, preventing direct inspection of record details. This is a genuine workflow gap; the earlier client read/open test refers to opening the record through the available edit action, not a dedicated read-only detail view.

### Code change
- Updated `admin.html` so client and project names are rendered as accessible, visually identifiable links.
- Selecting a name opens a detail view in the existing modal, showing the fields configured for that record.
- Project detail view resolves the related client name where available instead of showing only the raw client ID.
- Detail view provides explicit Close, Edit record and Delete actions.
- The existing Edit and Delete controls in the table remain available.

### Verification boundary
- GitHub accepted the code update in commit `a7424db03f33101e63f47276493f654c4967d9ba`.
- Browser behavior and GitHub Pages deployment have not yet been verified. The feature must be tested on the published site after the Pages workflow succeeds.
- Do not mark client/project detail-view testing as passed until the user confirms the names open the correct details and the actions work.


### Client/project detail-view browser verification update — 2026-12-30
- **Projects detail view: PASS (user-reported).** After the published site was refreshed, the user clicked the synthetic project name **Bluegrass Industrial Monitoring Pilot** and confirmed that its detail view opened.
- **Client detail view: PASS (user-reported).** The user had separately confirmed that the client name is now clickable and opens its detail view.
- This verifies that the newly deployed name-to-detail navigation is functioning for the tested client and project views.
- The detail-view Edit and Delete actions have not yet been exercised as part of this specific detail-view test. Project update/delete and refresh persistence remain pending.
- The project is synthetic test data and should remain until the remaining project tests are complete, then be deleted and cleanup confirmed.


### Projects update test — 2026-12-30
- **Update: PASS (user-reported).** From the project detail view, the user selected Edit record, changed the description to `Updated synthetic project — edit functionality verification.`, and confirmed the save succeeded.
- Project create and open/detail navigation have also been user-confirmed. Project delete, refresh persistence, and relationship behavior remain pending.


### Projects delete test — 2026-12-30
- **Delete: PASS (user-reported).** User confirmed the synthetic project was deleted from the Projects module.
- Project create, open/detail view, update and delete have now each been confirmed by the user for the synthetic project workflow.
- Refresh persistence and relationship behavior remain unverified. The synthetic project has been removed; no real project data was used.


### Contractors module — synthetic record creation — 2026-12-30
- **Create: PASS (user-reported).** User confirmed a synthetic contractor record saved successfully:
  - Alex Morgan
  - alex.morgan@example.com
  - 555-010-2020
  - Specialty: Industrial IoT Technician
  - Status: Applicant
  - Notes identify it as synthetic test data.
- No CV was attached during creation. CV upload/download/replacement and contractor edit/delete remain untested.
- This record is synthetic and must be removed after the contractor workflow tests.


### Contractor CV upload test — 2026-12-30
- **Upload/save: PASS (user-reported).** User attached a harmless dummy PDF to the synthetic Alex Morgan contractor record and confirmed the save succeeded.
- The result confirms the interactive upload/save flow from the user's browser. It does not independently verify the stored object, its privacy, MIME/size enforcement, or download behavior.
- Signed download, replacement, and deletion/cleanup remain pending.


### Contractor detail and CV download issue — 2026-12-30
- During interactive testing, user reported contractor names were not clickable and the CV download action could not be activated successfully.
- Source review confirmed contractor name cells were not included in the client/project detail-link condition. The CV download handler created a new-tab link after an asynchronous signed-URL request, which may be blocked by browser popup restrictions.
- Fix committed to `admin.html`: contractor names now open a detail view; contractor details show CV attachment status and a Download CV action; signed downloads navigate the current tab to the short-lived signed URL to avoid the asynchronous new-tab popup behavior.
- This is a code-level correction only. Browser verification and deployment are pending. Do not mark contractor detail or download as passed until the user tests the published update.


### Contractor detail navigation and CV download browser verification — 2026-12-30
- **CONT-DETAIL: PASS (user-reported).** After GitHub Pages deployment run #48 completed successfully, the user refreshed the admin portal, clicked the synthetic contractor **Alex Morgan** applicant name, and confirmed the contractor detail view opens.
- **CV-02: PASS (user-reported).** The user confirmed the dummy CV file downloads successfully from the contractor workflow.
- This verifies name navigation and the authorized user's download action in the published browser session. It does not independently verify storage object privacy, signed-URL expiry, replacement cleanup, deletion cleanup, or denial for unauthorized users.
- GitHub Pages workflow run #48 (`52791901940`) was the latest deployment run observed; it was in progress when first checked. The user subsequently confirmed it completed successfully before performing these browser tests.
- **Remaining contractor tests:** CV replacement (CV-03), contractor deletion and associated file cleanup (CV-04), and negative authorization test (CV-05) remain pending. Keep the synthetic Alex Morgan record and dummy CV until these tests are complete, then remove them and verify cleanup.


### Contractor CV replacement browser test — 2026-12-30
- **CV-03 upload/save: PASS (user-reported).** User replaced the dummy CV on the synthetic Alex Morgan contractor record with a second harmless dummy PDF and confirmed the save succeeded.
- This confirms the replacement form and save flow reported success in the user's browser. The new stored object path, old-object deletion, and any cleanup warning have not been independently inspected; storage cleanup therefore remains unverified.
- Keep the synthetic contractor until deletion/cleanup testing is complete. Do not use real applicant data or CVs for these tests.

- **Replacement feedback: PASS (user-reported).** User confirmed no warning or error appeared after saving the replacement CV. This is useful UI feedback, but does not independently prove that the previous storage object was deleted; cleanup remains unverified.


### Contractor deletion browser test — 2026-12-30
- **Contractor record deletion: PASS (user-reported).** User confirmed the synthetic Alex Morgan contractor record was deleted successfully.
- **CV object cleanup: Pending verification.** The record deletion result does not independently confirm that the associated replacement CV object, or any prior CV object, was removed from the private Storage bucket. No claim of file cleanup is made.
- The synthetic contractor record is now removed from the admin list. Remaining contractor security checks (unauthorized access denial) and storage-object cleanup verification are outstanding.


### Invoices module — initial synthetic test and detail-view defect — 2026-12-30
- **Create: PASS (user-reported).** User confirmed the synthetic invoice saved successfully using test-only information.
- **Read/detail navigation: FAIL (user-reported).** User reported the invoice number cannot be clicked to open invoice details, although the Edit action works.
- Source review confirmed the shared record-link condition currently covers client names, project names and contractor names, but not invoice numbers. The shared detail modal can display the configured invoice fields, but invoice client/project references should be resolved to readable names where available.
- A targeted code correction is being committed to make invoice numbers clickable and show invoice details with resolved client/project labels where possible. Deployment and browser retest remain pending.
- No real financial records or customer information should be used; the invoice is synthetic test data.


### Invoice detail and update browser verification — 2026-12-30
- **INV-02 Read/detail: PASS (user-reported).** User confirmed the synthetic invoice number now opens its detail view on the published admin portal.
- **INV-03 Update: PASS (user-reported).** User edited the synthetic invoice description to `Updated synthetic invoice — edit functionality verification.` and confirmed the save succeeded.
- Invoice deletion remains pending. Refresh persistence and linked client/project relationship behavior remain unverified. Continue using synthetic financial records only.


### Invoice deletion browser verification — 2026-12-30
- **INV-04 Delete: PASS (user-reported).** User confirmed the synthetic invoice `TEST-2026-001` was deleted successfully from the admin portal.
- Invoice create, detail/read, update and delete have now all been user-confirmed for the synthetic invoice workflow. Refresh persistence and linked client/project relationship behavior remain unverified. No real financial records were used.


### Expenses module — create and detail-view issue — 2026-12-30
- **EXP-01 Create: PASS (user-reported).** User confirmed a synthetic expense saved successfully using vendor name `Bluegrass Industrial Test Supplies LLC` and test-only information.
- **EXP-02 Read/detail: FAIL (user-reported).** User reported the expense row/name is not clickable to open details.
- Source review confirmed the shared detail-link condition covered client/project names, contractor names and invoice numbers, but not expense vendor names. The detail modal uses the configured expense fields; vendor, category and expense date now have explicit readable labels.
- Code fix committed to `admin.html` in commit `fba350a0af5c2a24e0173f3cb82e737e3ad72b1e`: expense vendor names now open the shared record detail view.
- **Deployment and browser retest pending.** Do not mark EXP-02 passed until the published portal is refreshed and the user confirms the detail view opens.
- Continue with synthetic data only; do not edit or delete real expense records.


### Expenses detail and update browser verification — 2026-12-30
- **EXP-02 Read/detail: PASS (user-reported).** After refreshing the published admin portal, the user clicked the synthetic vendor name **Bluegrass Industrial Test Supplies LLC** and confirmed the expense detail view opens.
- **EXP-03 Update: PASS (user-reported).** User edited the synthetic expense description to `Updated synthetic expense — edit functionality verification.` and confirmed the save succeeded.
- **EXP-04 Delete: Pending.** Delete only this synthetic expense after the user confirms the record is the test entry, then verify it disappears.
- Expense create, detail/read and update are now user-confirmed. Refresh persistence and storage/relationship behavior remain unverified. No real expense data was used.


### Expenses deletion browser verification — 2026-12-30
- **EXP-04 Delete: PASS (user-reported).** User confirmed the synthetic expense **Bluegrass Industrial Test Expense** (vendor: Bluegrass Industrial Test Supplies LLC) was deleted successfully and disappeared from the list.
- Expense create, detail/read, update and delete are now all user-confirmed for this synthetic workflow. Refresh persistence and broader relationship behavior remain unverified.
- The synthetic expense has been removed. No real expense records were used.


## Follow-ups module — 2026-12-30
- User created a synthetic follow-up record and reported that it saved successfully.
- User reported the follow-up subject was not clickable, so record detail/read test initially failed.
- Updated `admin.html` to make the `activities.subject` field a clickable detail link and added readable labels for follow-up subject, activity type, details, and next-action date.
- Code commit: `1c0d5991c2ecf3f5e75f764255f47e24c2f660c1`.
- User confirmed the follow-up subject is now clickable and opens the detail view after deployment (FUP-02 PASS, user-reported). User confirmed editing and saving the updated Details text succeeded (FUP-03 PASS, user-reported), and confirmed deletion of the synthetic follow-up succeeded (FUP-04 PASS, user-reported). All four follow-up CRUD/detail checks passed by user report. Synthetic test record deleted; no real customer data used. Refresh persistence and relationship behavior remain unverified.
- Synthetic test record is retained temporarily for the remaining tests; do not use real customer data.


### Client refresh-persistence browser test — 2026-12-30
- **Client refresh persistence: PASS (user-reported).** User created the synthetic client **Persistence Test LLC** (contact Jordan Smith, `jordan.smith@example.com`), refreshed the published admin dashboard, reopened Clients, and confirmed the record remained visible.
- This verifies that this synthetic client record survives a page refresh in the tested browser session. It does not yet verify persistence after sign-out/sign-in, across another browser/device, or persistence for the other modules.
- The synthetic client remains in the database temporarily for continued persistence testing; delete only this test record after the relevant checks are complete. No real customer data was used.


### Project refresh-persistence browser test — 2026-12-30
- **Project refresh persistence: PASS (user-reported).** User created the synthetic project **Persistence Test Project** (Industrial / Manufacturing, Planning) and confirmed it remained visible in Projects after refreshing the published admin dashboard.
- This verifies that this synthetic project record survives a page refresh in the tested browser session. It does not yet verify persistence after sign-out/sign-in, across another browser/device, or project relationship behavior.
- The synthetic project remains temporarily for further persistence checks; delete only this test record after the relevant checks are complete. No real project data was used.


### Contractor refresh-persistence browser test — 2026-12-30
- **Contractor refresh persistence: PASS (user-reported).** User created the synthetic contractor **Persistence Test Applicant** (email `persistence.test@example.com`, specialty Industrial IoT Technician, status Applicant) and confirmed it remained visible in Contractors after refreshing the published admin dashboard.
- This verifies that this synthetic contractor record survives a page refresh in the tested browser session. It does not verify CV attachment behavior, sign-out/sign-in persistence, cross-browser persistence, or storage-object lifecycle.
- The synthetic contractor remains temporarily for further persistence checks; delete only this test record after the relevant checks are complete. No real applicant data was used.


### Invoice refresh-persistence browser test — 2026-12-30
- **Invoice refresh persistence: PASS (user-reported).** User created the synthetic draft invoice **PERSIST-2026-001** (amount $150.00; issue date 2026-12-30; due date 2027-01-30) and confirmed it remained visible in Invoices after refreshing the published admin dashboard.
- This verifies that this synthetic invoice record survives a page refresh in the tested browser session. It does not verify sign-out/sign-in persistence, cross-browser persistence, or linked client/project behavior.
- The synthetic invoice remains temporarily for further persistence checks; delete only this test record after the relevant checks are complete. No real financial data was used.


### Expense refresh-persistence browser test — 2026-12-30
- **Expense refresh persistence: PASS (user-reported).** User created the synthetic expense **Persistence Test Expense** (vendor Persistence Test Supplies LLC, amount $75.00, category Equipment, date 2026-12-30) and confirmed it remained visible in Expenses after refreshing the published admin dashboard.
- This verifies that this synthetic expense record survives a page refresh in the tested browser session. It does not verify sign-out/sign-in persistence, cross-browser persistence, or linked-record behavior.
- The synthetic expense remains temporarily for further persistence checks; delete only this test record after the relevant checks are complete. No real expense data was used.


### Follow-ups refresh-persistence browser test — 2026-12-30
- **Follow-up persistence: PASS (user-reported).** User created the synthetic follow-up **Persistence Test Follow-up** (details: "Testing follow-up persistence after refresh."; status Open; due date 2026-12-31) and confirmed it remained visible in Follow-ups after refreshing the published admin dashboard.
- This verifies that this synthetic follow-up survives a page refresh in the tested browser session. It does not verify sign-out/sign-in persistence, cross-browser persistence, or linked client/project behavior.
- The synthetic follow-up remains temporarily for further persistence checks; delete only this test record after the relevant checks are complete. No real customer data was used.


### Client sign-out/sign-in persistence browser test — 2026-12-30
- **Client authenticated-session persistence: PASS (user-reported).** After signing out and signing back in through the admin portal, the user confirmed the synthetic client **Persistence Test LLC** remained available in Clients.
- This verifies visibility of this test record after a fresh authenticated session in the tested browser. It does not establish cross-browser/device persistence or complete authentication/security behavior.
- The synthetic client remains temporarily for further testing; remove it after all planned persistence and relationship checks. No real customer data was used.


### Project sign-out/sign-in persistence browser test — 2026-12-30
- **Project authenticated-session persistence: PASS (user-reported).** Following sign-out and sign-in, the user confirmed the synthetic project **Persistence Test Project** remained visible in Projects.
- This verifies visibility of this test record after a fresh authenticated session in the tested browser. It does not establish cross-browser/device persistence or complete authentication/security behavior.
- The synthetic project remains temporarily for further testing; remove it after all planned persistence and relationship checks. No real project data was used.


### Contractor sign-out/sign-in persistence browser test — 2026-12-30
- **Contractor authenticated-session persistence: PASS (user-reported).** Following sign-out and sign-in, the user confirmed the synthetic contractor **Persistence Test Applicant** remained visible in Contractors.
- This verifies visibility of this test record after a fresh authenticated session in the tested browser. It does not establish cross-browser/device persistence, CV file access, or complete authentication/security behavior.
- The synthetic contractor remains temporarily for further testing; remove it after all planned persistence and relationship checks. No real applicant data was used.


### Invoice sign-out/sign-in persistence browser test — 2026-12-30
- **Invoice authenticated-session persistence: PASS (user-reported).** Following sign-out and sign-in, the user confirmed the synthetic invoice **PERSIST-2026-001** remained visible in Invoices.
- This verifies visibility of this test record after a fresh authenticated session in the tested browser. It does not establish cross-browser/device persistence, payment processing, or linked-record behavior.
- The synthetic invoice remains temporarily for further testing; remove it after all planned persistence and relationship checks. No real financial data was used.


### Expense sign-out/sign-in persistence browser test — 2026-12-30
- **Expense authenticated-session persistence: PASS (user-reported).** Following sign-out and sign-in, the user confirmed the synthetic expense **Persistence Test Expense** remained visible in Expenses.
- This verifies visibility of this test record after a fresh authenticated session in the tested browser. It does not establish cross-browser/device persistence, payment/accounting integration, or linked-record behavior.
- The synthetic expense remains temporarily for further testing; remove it after all planned persistence and relationship checks. No real expense data was used.


### Follow-up sign-out/sign-in persistence browser test — 2026-12-30
- **Follow-up authenticated-session persistence: PASS (user-reported).** Following sign-out and sign-in, the user confirmed the synthetic follow-up **Persistence Test Follow-up** remained visible in Follow-ups.
- This verifies visibility of this test record after a fresh authenticated session in the tested browser. It does not establish cross-browser/device persistence, linked-record behavior, or complete authentication/security behavior.
- The synthetic follow-up remains temporarily for further testing; remove it after all planned persistence and relationship checks. No real customer data was used.


### Synthetic client/project/invoice relationship checks — 2026-12-30
- **Project → Client relationship: PASS (user-reported).** In the `Persistence Test Project` detail view, the user confirmed the `Persistence Test LLC` client is visible.
- **Invoice → Client relationship: PASS (user-reported).** In invoice `PERSIST-2026-001`, the user confirmed the `Persistence Test LLC` client can be seen/selected.
- These checks establish the visible client association in the tested UI; they do not independently verify database foreign-key integrity, all relationship operations, or cross-role access. Synthetic test records only.


### Relationship testing — 2026-12-30
- User-confirmed: `PERSIST-2026-001` displays/links to `Persistence Test LLC` as its client.
- User-confirmed: `PERSIST-2026-001` displays/links to `Persistence Test Project` as its project.
- Reverse project-to-invoice relationship visibility remains under test; no claim yet that the invoice appears from the project detail view.

- User-confirmed reverse relationship: `Persistence Test Project` shows related invoice `PERSIST-2026-001`. Project ↔ Invoice relationship verified in both directions.


### Follow-up relationship testing — 2026-12-30
- User confirmed `Persistence Test Follow-up` can be linked to `Persistence Test LLC` and `Persistence Test Project`.
- This records the forward follow-up-to-client/project association check; reverse visibility from the client/project detail pages has not yet been verified.

- User-confirmed reverse relationship: `Persistence Test LLC` displays related project `Persistence Test Project`. Client ↔ Project relationship is verified in both directions.

- User-confirmed reverse relationship: `Persistence Test LLC` displays related invoice `PERSIST-2026-001`. Client ↔ Invoice relationship is verified in both directions.

- User-confirmed reverse relationship: `Persistence Test LLC` displays related activity/follow-up `Persistence Test Follow-up`. Client ↔ Follow-up relationship is verified in both directions.

- User-confirmed reverse relationship: `Persistence Test Project` displays related activity/follow-up `Persistence Test Follow-up`. Project ↔ Follow-up relationship is verified in both directions.


### Final contractor persistence reconfirmation — 2026-12-30
- User reconfirmed `Persistence Test Applicant` remains visible in Contractors after signing out and back in. This corroborates the earlier contractor sign-out/sign-in persistence PASS.


### Synthetic QA data cleanup — 2026-12-30
- User confirmed deletion of temporary contractor `Persistence Test Applicant` from the Contractors module.
- Remaining temporary persistence records to clean up: `Persistence Test LLC`, `Persistence Test Project`, `PERSIST-2026-001`, `Persistence Test Expense`, and `Persistence Test Follow-up`.

- User confirmed deletion of temporary client `Persistence Test LLC` from the Clients module. Remaining temporary records: `Persistence Test Project`, `PERSIST-2026-001`, `Persistence Test Expense`, and `Persistence Test Follow-up`.

- User confirmed deletion of temporary project `Persistence Test Project` from the Projects module. Remaining temporary records: `PERSIST-2026-001`, `Persistence Test Expense`, and `Persistence Test Follow-up`.

- User confirmed deletion of temporary invoice `PERSIST-2026-001` from the Invoices module. Remaining temporary records: `Persistence Test Expense` and `Persistence Test Follow-up`.

- User confirmed deletion of temporary expense `Persistence Test Expense` from the Expenses module. Remaining temporary record: `Persistence Test Follow-up`.

- User confirmed deletion of temporary follow-up `Persistence Test Follow-up` from the Follow-ups module. All six temporary persistence test records have now been reported deleted: client, project, contractor, invoice, expense, and follow-up. This records user confirmation; no independent database-wide absence query was performed.


### Access-control security review — initial read-only findings (2026-12-30)
- Supabase project `iot-ai-consulting` is `ACTIVE_HEALTHY` on PostgreSQL 17.12.
- RLS is enabled on the seven business tables (`profiles`, `clients`, `projects`, `contractors`, `invoices`, `expenses`, `activities`). The six business-record tables have authenticated ALL policies gated by `private.is_admin()` in both USING and WITH CHECK; `profiles` SELECT is restricted to self or admin.
- `private.is_admin()` is SECURITY DEFINER in the non-exposed `private` schema and has an explicitly empty search_path.
- `private-business-files` bucket is configured as private (`public=false`). `storage.objects` has one policy restricting all operations for this bucket to authenticated users satisfying `private.is_admin()`.
- Catalog inspection shows `anon` has table-level grants on `storage.objects`, but no anon RLS policy exists for `storage.objects`; anonymous access is therefore not demonstrated and must still be negatively tested. Consider reviewing least-privilege grants in a separate approved hardening change; no grants or policies were changed in this review.
- Only one profile exists and it has role `owner`; no ordinary `member` account is currently available. Therefore a real authenticated-member denial test and private-CV denial test cannot yet be completed.
- Supabase security issue check reports one warning: leaked-password protection disabled. No other security issue was returned by this check. Enablement requires review in Supabase Authentication password-security settings; no setting was changed.
- No database, auth, storage, or permission changes were made during this read-only review.
