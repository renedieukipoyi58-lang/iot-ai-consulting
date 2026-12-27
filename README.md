# IoT AI Consulting

Official company website and private business-management portal.

## Website and portal
- Public website: `index.html`
- Private admin portal: `admin.html`
- Hosting target: GitHub Pages
- Default branch: `main`

## Publish with GitHub Pages
1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Save. The workflow at `.github/workflows/pages.yml` deploys the repository after pushes to `main`.

The public website and admin portal are separate pages. The admin portal is not accessible to visitors without an authorized Supabase account and an `owner` or `admin` profile role.

## Supabase backend
The portal connects to the separate Supabase project `iot-ai-consulting`. The browser uses only the project's publishable key; never add a Supabase secret or service-role key to this repository.

Database tables:
- `clients`, `projects`, `contractors`
- `invoices`, `expenses`, `activities`
- `profiles` for role-based access

Row Level Security is enabled on all public tables. Business records are restricted to owner/admin roles. Contractor CV files are stored in the private `private-business-files` bucket with admin-only access. New Auth users receive a profile with the `member` role by database trigger; an owner must promote approved administrators.

## First administrator setup
1. In Supabase Dashboard, open **Authentication → Users** for this project and create/invite the first company user.
2. Open **Authentication → URL Configuration** and add the exact admin portal URL to the allowed redirect URLs:
   `https://renedieukipoyi58-lang.github.io/iot-ai-consulting/admin.html`
3. Once the user has been created, promote that user's profile to `owner` in the SQL Editor using the user's verified email:

```sql
update public.profiles
set role = 'owner'
where id = (select id from auth.users where email = 'YOUR_VERIFIED_EMAIL');
```

4. Sign in at `admin.html` using that email. The portal sends a one-time magic link and does not allow public self-registration.

Do not share service-role keys or passwords. Add staff as `member` first; only trusted administrators should receive `admin` permissions.

## Important limitations
- The public consultation enquiry and contractor application forms are not yet connected. Do not collect confidential information through the public website until those forms are built, tested and connected to an approved workflow.
- Dashboard revenue and expense totals reflect manually entered records. They are not yet reconciled with a bank, Stripe or accounting platform.
- The suggested domain `iotai.consulting` is not registered or configured by this repository.
