# Changelog

All notable changes to Quokkora POS are listed here. The version number matches the release package and `package.json`.

## [2.0.2] — 24 December 2026

Initial CodeCanyon release.

### Point of Sale
- Three POS layouts (Counter, Lane, Beam), product search, barcode scanner and camera scanning, scale barcodes, weighed items, variants and kits.
- Batch and expiry tracking with FEFO picking and expiry blocking.
- Line, order and group discounts with optional manager approval limits, held orders, split payments, cash, card, custom tenders, store credit, loyalty points, customer credit and change calculation.
- Thermal receipt printing (58 mm / 80 mm), browser print, ESC/POS auto-print, cash drawer kick, email receipts and public receipt links.
- Offline POS mode with IndexedDB outbox and automatic sync when the connection returns.
- Shift management, cash in/out, X/Z reports, no-sale and cash variance tracking.
- Customer-facing display (same-device broadcast and separate display mode), kiosk self-ordering with pickup numbers, payment at kiosk or counter, and a staff kiosk order queue.

### Catalog & Inventory
- Products, categories, brands, units, measurement categories, variants, kits, shelves, labels and bulk image tools.
- CSV/XLSX import and export for products and inventory documents.
- Multi-store stock, low-stock alerts, oversold view, batch tracking, movement history, shelf locations, adjustments, stock takes and transfers.
- Purchase orders, partial receiving, back-order receiving, purchase returns, supplier payments, advances and attachments.

### Sales, Customers & Accounting
- Sales history, sale details, receipts, returns/refunds, void sales, quotations with public share links and online accept/decline, credit notes, customer payments and channel orders.
- Customer profiles, groups, addresses, credit limits, statements, store-credit wallet and loyalty programme.
- Double-entry accounting: chart of accounts, mappings, fiscal years and periods, opening balances, journal, automatic posting and reversal recovery.
- Trial balance, profit & loss, balance sheet, cash flow, general ledger and 31 reports with CSV, XLSX and PDF export.
- Saved reports and scheduled report emails with attachments.

### Restaurant Module
- Retail and restaurant workspaces in the same installation.
- Dining areas, tables, parties, shared seating, table transfers, takeaway and dine-in conversion.
- Menu, modifiers, recipes, ingredients and preparation stations.
- Kitchen order tickets (KOT), dish-level tracking, live kitchen display, KOT history and printing.
- Restaurant billing, service charge, packing fee, split payments, cancellations, refunds, waste tracking and trading-day reports.

### Integrations
- Quokkora Assistant powered by OpenRouter with 25 permission-scoped tools, saved per-user/store conversations, AI-generated suggestions and optional Tesseract OCR for image uploads.
- Live Stripe Checkout sessions, webhook signature verification and refunds.
- Payment gateway checkout adapters for Flutterwave, Razorpay, Paystack and Mercado Pago, plus UPI QR with manual confirmation.
- Shopify Admin API and WooCommerce REST API v3 sales-channel sync (catalog, stock, customers, orders and mappings).
- WhatsApp Click-to-Chat and Meta WhatsApp Cloud API template sending.
- Header/footer script settings, webhooks and custom fields.

### Administration & Security
- First-run installer with Retail/Restaurant store type and optional SaaS mode.
- Role-based access control with granular permissions, per-store roles, active-store scoping, audit log, session management, login rate limiting and optional TOTP two-factor authentication.
- Email change confirmation, password reset, real SMTP configuration and test email.
- Scheduled jobs via `/api/cron`, backups, system health, PWA support, responsive UI, light/dark themes and English/Arabic (RTL)/French UI support.

### Deployment & Documentation
- One-command Ubuntu/Debian VPS deployment script (`deploy.sh`) installing PostgreSQL, Nginx, HTTPS, Bun, Tesseract and Quokkora POS.
- 52-page in-app user guide at `/docs`.
- Offline `Documentation/documentation.html` plus online documentation.
- 31 reports, demo seed data and smoke test script.

---

### Upgrade notes

- Copy `.env.example` to `.env` and set `DATABASE_URL`, `AUTH_SECRET` and `APP_URL`.
- Run `bun install`, `bun run db:push` and (for demo data) `bun run db:seed`.
- In production, set `CRON_SECRET` and schedule `/api/cron` every minute.
