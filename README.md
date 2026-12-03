# MedStock — Pharmacy Management & Customer Marketplace

This package upgrades the existing MedStock `index.html` in place. The original pharmacy-management interface and operational workflows are retained, with a separate first-screen choice for Pharmacy and Customer experiences.

## Run locally
1. Extract the ZIP.
2. Open `index.html` in a modern browser.
3. For camera barcode scanning, serve the folder on HTTPS or localhost (camera APIs are usually blocked on ordinary `file://` pages).
4. Select **I own / operate a Pharmacy** to register a local demo profile and choose a workspace, or **I am a Customer** to enter the marketplace.

Optional local server: `python -m http.server 8000`, then open `http://localhost:8000`.

## Included
- Separate Pharmacy / Customer entry screen.
- Local pharmacy profile setup and workspace selection for Administrator/Owner, Manager, Pharmacist and Delivery Partner.
- Role-oriented navigation and landing dashboards; delivery partners open the delivery workspace rather than an Access Denied placeholder.
- Existing modules retained: dashboard, inventory, medicines, expiry, POS, orders, purchases, suppliers, customers, delivery/map, prescriptions, medication safety, recalls, employees, finance, branches, barcode scanning, reports and related modules.
- Customer marketplace with pharmacy selection, in-stock/unexpired catalogue, medicine search, cart, quantity controls, checkout and order history.
- Customer orders appear in the existing pharmacy order queue. Inventory is rechecked at checkout and reserved once at order placement in this local demo.
- Existing order timeline, delivery assignment, simulated route progress and local persistence.

## Important limitations
This is a frontend-only local demo, not a production marketplace or secure multi-tenant application. Profile and role selection are convenience flows, not authentication or authorization. Records are stored in browser `localStorage` and are not shared across devices/users. Clearing browser data may remove them. The fallback marketplace pharmacy is explicitly labelled as a demo profile.

No real OTP/SMS, email, WhatsApp, payment processing, live GPS, production road routing, secure prescription storage, cross-device sync, backend authentication/database or Row Level Security is configured. Delivery progress remains simulated. The demo cannot verify pharmacy licences or make clinical decisions. Prescription medicines require qualified pharmacist review before dispensing.

## Production work still required
- Backend API/database with tenant-scoped pharmacy, customer, inventory, batch, order and stock movement records.
- Server-enforced authentication, roles, pharmacy isolation and Row Level Security.
- Transactional stock reservations to prevent concurrent overselling.
- Secure prescription storage and audit logging.
- Configured OTP/communications and payment providers.
- Rider-side location permission and secure realtime location service.
- Production routing/geocoding, HTTPS deployment, backups and security/privacy review.

## Files
- `index.html` — existing application, preserved and upgraded.
- `README.md` — setup and integration notes.
- `FEATURE_INVENTORY.txt` — original feature inventory.
