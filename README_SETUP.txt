# Gupta Store Manager — Cloud Sync starter

## What this version does
- Shared login: both shop phones use the same email/password.
- Cloud database: sales and customer payments are stored in Supabase.
- Live refresh: changes from one phone are reflected on the other.
- Sales, customer-wise balance, payments and date-filtered history.

## Setup (one time)
1. Create a free project at https://supabase.com/ and note its database password.
2. In the project, open SQL Editor → New query. Paste all of `supabase_schema.sql` and run it.
3. In Project Settings → API, copy the Project URL and the anon/publishable key. Never use the `service_role` secret key in this browser app.
4. Open `index.html` on your hosting, enter Project URL and anon/publishable key, then choose “नया अकाउंट बनाएँ”.
5. Complete email confirmation if Supabase asks for it, then log in.
6. On the second phone, open the same hosted app and log in with the same email/password.

## Important
- This is a browser app scaffold; it must be hosted on HTTPS for reliable use on phones. GitHub Pages or Netlify can host the static files.
- Internet is required to write/sync cloud records. Offline entry queue is not implemented in this starter.
- Use a dedicated shop email and a strong password. Since both people share one login, activity is not separated by staff member.
- Export/backup and GST invoice features are not included yet.
- Do not share the Supabase service_role key. Only the anon/publishable key belongs in the browser.
