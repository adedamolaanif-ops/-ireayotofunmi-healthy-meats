IREAYOTOFUNMI HEALTHY MEATS - WEBSITE UPDATE

Files:
- index.html: customer storefront. It loads products from Supabase and saves a customer order using the place_customer_order RPC before opening WhatsApp.
- admin.html: private admin dashboard. Open /admin.html and sign in using the administrator account created by the business owner.

Deployment:
Upload/commit index.html and admin.html to the ROOT of the existing GitHub repository connected to Netlify. Keep the existing Netlify publish directory as '.' and build command blank.

Security notes:
The browser key in these files is the Supabase publishable key, not a service-role key. Never put a service-role key or database password in website files. Admin data access relies on Supabase Auth, the is_admin() function and existing RLS policies. Keep the mother's admin login private. The dashboard does not collect payments. Delivery fees are confirmed separately.

Important pre-launch test:
Have the business owner test a small test order, verify it appears in the dashboard, then delete/cancel the test record as appropriate. Verify admin login and product edits before announcing the site publicly. Confirm the WhatsApp number and all prices with the business owner.
