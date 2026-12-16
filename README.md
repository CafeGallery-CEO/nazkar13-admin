# NazKar13 Admin (stand-alone site)
Host this folder as its own site (e.g. a second GitHub Pages repo `nazkar13-admin`). It talks to the same NazKar13 API (Cloudflare Worker + D1 database) as the store.
Sign in with the API address and the ADMIN_PASSWORD secret.

Layout (v4): left sidebar (Dashboard, All Orders, Customers, Stock, Product Models), top bar with live status, new-order bell and refresh.
- Dashboard: tiles for orders today, new orders, sales this month and low stock, recent orders, fulfilment progress, 7-day chart, low-stock list.
- All Orders: search, date range, customer filter, status pills, paged table, Preview dialog (items, notes, status, printable invoice), View customer.
- Customers: search, notes, CSV export, View orders.
- Product Models: one photo per product model (resized in the browser, stored in the API database). Every size of a model shows the same photo on the store.
- Stock: Product Model column after Tyre Description (also in CSV upload/download); search, status pills (low, out, not tracked), add/edit/delete tyres, quantities, CSV upload/download.
Edit the `BIZ` line at the top of the script to show your address, phone, email and VAT number on invoices.
