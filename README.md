# NazKar13 Admin (stand-alone site)
Host this folder as its own site (e.g. a second GitHub Pages repo `nazkar13-admin`). It talks to the same NazKar13 API (Cloudflare Worker + D1 database) as the store.
Sign in with the API address and the ADMIN_PASSWORD secret. Tabs: Orders (status updates), Customers (CSV export), Stock (upload/download CSV; applying replaces the live store's stock).
Setup steps are in the store README ("Orders, admin and live stock").
