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
