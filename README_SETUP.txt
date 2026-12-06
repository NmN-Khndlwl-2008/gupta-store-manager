GUPTA STORE MANAGER — CLOUD APP STARTER

Included: sales entry, customer-wise outstanding ledger, payment collection, date-filtered transaction history, shared login, Supabase cloud database/live refresh, JSON backup download, installable PWA shell.

SETUP
1) Create a Supabase project at https://supabase.com/ (choose a region close to India if available).
2) Supabase → SQL Editor → New query → paste supabase_schema.sql → Run.
3) Supabase → Project Settings → API. Copy Project URL and anon/publishable key. NEVER use service_role/secret key in this browser app.
4) Upload all files in this folder to a static HTTPS host (GitHub Pages/Netlify). Do not upload only index.html; keep manifest, icon and sw.js beside it.
5) Open the hosted URL, enter Project URL + anon/publishable key, create the shop account. Complete email confirmation if prompted, then log in.
6) On the second phone, open the same URL and log in with the SAME email/password.
7) In Chrome Android, menu → Add to Home screen / Install app.

IMPORTANT LIMITATIONS
- Cloud connection and all sales entry require internet; offline entry and later automatic sync are NOT implemented.
- Both phones use one shared login; staff-wise attribution is not recorded.
- JSON Backup downloads the current cloud records. Keep backups safe.
- Sales and payment entries can now be edited or deleted from the transaction cards/history. Editing date/customer/amount recalculates customer balances from the updated records. Deleting a sale removes that sale; deleting a payment increases the customer balance by that payment amount. GST invoices are not implemented.
- Never share your Supabase service_role key or account password in chat.

EDIT / DELETE
- Open हिसाब-किताब. Each sale and payment has Edit and Delete buttons.
- Edit allows correcting date and customer name; sale entries also allow product, quantity, bill and received amount changes.
- Payment edits are checked against the selected customer's available outstanding balance.
- Delete asks for confirmation. A deleted sale or payment cannot be restored except from a backup.
- After updating files on GitHub, reload the website. If an old version remains, close the app and reopen it once so the updated service-worker cache installs.
