# Hopey's POS

Offline-ready browser POS starter for Hopey's Store.

## Features
- Dashboard with daily sales, cash, credit, low-stock and GCash summary
- Product inventory with barcode field, stock, cost, piece/half-dozen/dozen/pack pricing
- Sales cart, barcode/search field, cash/GCash/credit/split payment, stock deduction and printable receipt
- Customer accounts, balances, payment records and Suki points
- GCash cash-in/cash-out service records, fees and reference numbers
- Cash movement log, sales history/CSV export, user accounts, backup and restore
- Installable PWA shell and service-worker caching

## Initial login
- Username: admin
- Password: 092519

Change the initial admin password before using this with real transactions. This starter currently stores records in browser local storage on the device. Use the Backup & Restore screen regularly. Data is not yet synchronized between different devices or connected to a live payment processor. GCash entries are accounting records only; they do not initiate transfers.

## Run
Deploy the repository as a static site (for example, Vercel). Open the deployed HTTPS URL in a modern browser. Once loaded, the app shell can be cached for offline use.
