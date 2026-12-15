# TamuBites implementation package

This package hardens the supplied TamuBites Supabase MVP. It keeps the current Supabase architecture and preserves existing product, customer and order data.

## Package contents

- `index.html` — updated customer storefront, checkout, order lookup and staff order interface.
- `schema_initial.sql` — the original database setup script supplied for this audit. Use only for a brand-new database.
- `TamuBites_security_payment_migration.sql` — migration for a database where the original `schema.sql` has already been run.
- `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon.svg` — PWA metadata, app-shell caching and icons.
- `README_TamuBites_implementation.md` — deployment and verification instructions.

## 1. Back up the database first

Before changing a live Supabase project, create a database backup or export the relevant tables. Do not run the migration against production before testing it on a staging project.

## 2. Apply the database SQL

### If the original TamuBites schema is already installed

Run `TamuBites_security_payment_migration.sql` in Supabase SQL Editor. It is written as an additive migration and does not drop the existing product, customer or order tables.

### If this is a brand-new Supabase project

1. Run `schema_initial.sql` once.
2. Then run `TamuBites_security_payment_migration.sql`.

Do not repeatedly run `schema_initial.sql`; it is the original one-time setup script, not an idempotent migration framework.

### Legacy order reconciliation

The migration deliberately does not assume that old orders marked Delivered/Collected were paid. The original application did not record payment verification. Reconcile old transactions against the M-Pesa statement or cash records. For legacy orders, staff can verify an M-Pesa code retained on the order or confirm cash received, but do not mark an order paid without evidence.

## 3. Configure the frontend

Open `index.html` and replace:

```js
const SUPABASE_URL = 'https://YOUR-PROJECT.supabase.co';
const SUPABASE_ANON_KEY = 'YOUR-ANON-KEY';
```

Use the project URL and the **anon/publishable key** from Supabase Project Settings → API. Never put the `service_role` key in browser code.

The public anon key is expected to be visible in a browser. Security depends on Row Level Security, restricted table grants and the RPC permission checks in the SQL.

## 4. Create staff access

1. Create the staff user's account in Supabase Authentication → Users.
2. Copy that user's UUID.
3. Add the UUID to the staff allow-list using the SQL Editor:

```sql
insert into public.staff(user_id)
values ('PASTE-AUTH-USER-UUID-HERE')
on conflict (user_id) do nothing;
```

Only users listed in `public.staff` can use staff-only RPCs. Do not expose the staff table to public users.

## 5. Deploy the website

Deploy these files together at the root of the same Vercel project:

- `index.html`
- `manifest.webmanifest`
- `sw.js`
- `icon-192.png`
- `icon-512.png`

`icon.svg` is the editable source for the supplied app icon. The HTML and service worker use root-relative paths, so deploy the files at the site root rather than in a nested folder.

After deployment, open the site over HTTPS and refresh once so the service worker can install. If you change the cached shell in a later release, increment `CACHE_NAME` in `sw.js` to force a new cache version.

## 6. Updated payment and order workflow

- If a customer enters an M-Pesa code, the order is recorded as `Awaiting verification`.
- Staff must compare the code and exact order amount against the official M-Pesa confirmation/statement, then use **Verify M-Pesa payment**.
- If no Till code was submitted, staff can use **Confirm cash received** only after physically receiving the exact amount.
- Staff cannot complete an order until its payment status is `Paid`.
- The order lifecycle is validated by the database; invalid status jumps are rejected.
- Points are awarded only after payment is verified and the order is Delivered or Collected.
- Points redeemed at checkout are reserved; if an unpaid/unfulfilled order is cancelled, the reserved points are returned.
- A paid order must have its customer refund completed and recorded before it can be cancelled. The refund button records an already-completed external refund; it does not send money.
- The customer must still tap **Send** in WhatsApp. Opening WhatsApp does not send the order automatically.

## 7. Offline behaviour

The PWA caches the application shell, icons, manifest and Supabase JavaScript library. It also retains the last successfully loaded public menu for browsing. Orders, authentication, payment verification, order lookup and database writes still require an internet connection. This is not full offline ordering or background synchronization.

## 8. Verification checklist before launch

Use a staging project and test all of the following:

1. Load the menu and verify every product option and price.
2. Place a collection order with no M-Pesa code; confirm it is `Awaiting payment`.
3. Place a delivery order; confirm address is mandatory and the configured delivery fee is added.
4. Place an order with an M-Pesa code; confirm it is `Awaiting verification`.
5. Try to mark an unpaid order Delivered/Collected; the database must reject it.
6. Verify an M-Pesa payment with the exact code and amount; try a wrong amount and a reused code too.
7. Confirm cash received on an order without an M-Pesa code.
8. Confirm points are not awarded when an order is only Delivered/Collected but payment is not Paid.
9. Confirm points are awarded once, only when both Paid and Delivered/Collected are true.
10. Redeem points, cancel an eligible unpaid order, and verify the reserved points are returned once.
11. Try invalid order-status jumps and confirm they are rejected.
12. Try five incorrect customer PIN attempts and confirm the temporary lockout.
13. Confirm non-staff users cannot read staff orders or call staff-only RPCs.
14. Test WhatsApp on a phone and confirm the customer must press Send.
15. Test the installed PWA online and offline; confirm offline mode is browsing-only.

## 9. Known limitations still requiring a later phase

- M-Pesa verification is manual. No Safaricom Daraja STK Push or automatic payment callback is implemented.
- Staff payment verification is an attestation step: the staff member must check the official M-Pesa record. The application cannot independently query Safaricom.
- There is no automated WhatsApp API integration, SMS gateway or delivery-rider tracking.
- The current staff screen is an order/payment console, not a full business administration dashboard. Product editing, stock, recipes, procurement, promotions, customer support and detailed reporting remain future modules.
- The PIN is four digits. The migration adds a per-phone temporary lockout, but it is not a replacement for phone OTP verification or IP-level abuse controls. A production-scale deployment should move customer verification to an OTP flow and add edge/API rate limiting.
- Full refunds for already Delivered/Collected orders require a separately approved workflow; the supplied refund RPC intentionally does not support them.
- The project remains on Supabase. Moving to Google Sheets/Apps Script would be a separate backend migration.
