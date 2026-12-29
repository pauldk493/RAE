RAE COOPERATIVE WEBSITE SETUP

1. Upload the contents of this folder to your GitHub repository/hosting. Keep css/, js/, supabase/ and images/ folders.
2. Add your approved logo at images/rae-logo.jpg and farm photo at images/rae-farm.jpg.
3. Open js/app.js and replace YOUR_SUPABASE_PROJECT_URL and YOUR_SUPABASE_PUBLISHABLE_KEY. Never put a service-role/secret key in browser code.
4. In Supabase SQL Editor, run supabase/rae_schema.sql.
5. In Supabase Authentication URL Configuration, set Site URL to your deployed HTTPS site and add the deployed site's redirect URL (including reset-password.html).
6. Register your own account, confirm email, then promote your trusted account with: UPDATE public.profiles SET role='admin',status='approved' WHERE email='YOUR_EMAIL';
7. Test registration, email confirmation, login, dashboard, password recovery, contact form, membership enquiry, admin approval and logout.

IMPORTANT: Membership approval is manual. Savings/loan products and terms are illustrative and require RAE management approval. Executive details and news are placeholders. Approve privacy notice and terms before collecting real member data. Add anti-spam/rate limiting and obtain a security review before public launch.
