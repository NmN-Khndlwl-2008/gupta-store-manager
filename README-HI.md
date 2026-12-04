# Gupta Store Manager v0.2

This is a responsive web app / installable PWA prototype focused on Sales + Inventory.

## Included
- Dashboard: today's sales, received amount, due amount
- New sale: customer, product, quantity, rate, paid amount, payment method
- Sales history and search
- Add/edit products, category, unit, selling rate, opening stock, purchase-cost field
- Basic stock reduction on sale
- JSON backup and restore
- Responsive mobile + desktop layout
- Basic service-worker app-shell cache and PWA manifest

## Important limitations
- Data is saved in the current browser/device only. There is NO two-phone sync or cloud database in this build. Father and user will NOT see the same data yet.
- Offline behavior is basic and must be tested; app data remains local to that browser. Backup regularly.
- Stock handling is a basic placeholder: stock is clamped at zero, no stock-in/purchases/returns/adjustment history/unit conversion. Deleting a sale does not restore stock.
- No GST invoice, tax calculations, customer payment ledger, supplier management, expense tracking, profit reports, login or permissions yet.
- Default rates are examples only. Confirm actual prices and units before using.
- This is not yet suitable as the shop's sole official accounting record.

## Run locally
Open `index.html` for a quick browser preview. For proper PWA/service-worker behavior, serve the folder over HTTPS or a local development server.

## Install on Android (PWA)
Deploy the folder to an HTTPS host, open its URL in Chrome on Android, then Chrome menu > Install app / Add to Home screen. The same hosted URL can be used on both phones, but data remains separate until cloud sync is implemented.

## Native APK
This ZIP is not a compiled APK. A signed native APK needs an Android build environment (Android Studio + Android SDK) and a Capacitor wrapper/build step. I cannot claim an APK is ready until it is actually compiled and tested.

## Next required development stage
Implement IndexedDB, authenticated cloud sync with conflict-safe writes, stock movement ledger, customer payment ledger, robust offline queue and tests. GST invoice requires verified legal name, GSTIN, state code, HSN/tax rates and invoice series.
