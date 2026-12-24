# Quokkora POS — Documentation

**Version 2.0.2** · Next.js 16 · React 19 · TypeScript · Prisma · PostgreSQL

Quokkora POS is a complete self-hosted Point of Sale, Inventory, Restaurant and Accounting system. Run retail shops, supermarkets, pharmacies, cafés and restaurants from one modern dashboard — with an offline-ready POS, barcode and camera scanning, batch and expiry tracking, purchasing, loyalty, quotations, self-order kiosk, customer display, double-entry accounting, 31 reports and a built-in AI assistant.

Buyers receive the full source code, demo seed data, a one-command VPS deploy script, a 52-page in-app user guide and this documentation. No monthly subscription and no per-store fees.

## What is included

- Full Next.js 16 source code (`src/`, `prisma/`, `public/`, `scripts/`), TypeScript strict mode, Tailwind CSS v4 and shadcn/ui.
- Prisma schema and demo seed for PostgreSQL.
- One-command Ubuntu/Debian VPS installer (`deploy.sh`) with Nginx, HTTPS, Bun and optional Tesseract OCR.
- In-app documentation at `/docs` (52 guides, FAQ, troubleshooting and glossary) plus this offline help file.
- `CHANGELOG.md`, `Documentation/THIRD_PARTY_LICENSES.md` and online documentation for quick access.
- Seller's Envato Market license (Regular or Extended, as purchased on CodeCanyon).

> **Demo accounts (included seed data):**
> - Admin: `admin@example.com` / `admin123`
> - Cashier: `cashier@example.com` / `cashier123`
>
> On a real installation, sign in with the account you create in the installer and change any demo passwords before going live.

## Screenshots

![Quokkora Assistant](screenshots/07-assistant.jpg)

*Quokkora Assistant — built-in OpenRouter AI agent that answers from live store data and can create, update, bulk-import or delete records with permission checks and audit logs.*

![Dashboard](screenshots/01-dashboard.jpg)

*Dashboard — daily sales, profit, low-stock alerts, top products and recent activity.*

![Point of Sale](screenshots/02-pos.jpg)

*Point of Sale — search, barcode scanning, order discount, split payments and receipts.*

![Inventory](screenshots/03-inventory.jpg)

*Inventory — multi-store stock, low-stock alerts, batches, adjustments, transfers and stock takes.*

![Reports](screenshots/04-reports.jpg)

*Reports — 31 built-in reports with CSV, Excel and PDF export.*

![Restaurant](screenshots/05-restaurant.jpg)

*Restaurant workspace — floor, tables, KOTs, menu, recipes and trading-day reports.*

![Accounting](screenshots/06-accounting.jpg)

*Accounting — chart of accounts, double-entry journal, statements and reports.*

## Requirements

- **Bun 1.1+** (recommended) or Node.js 20+, and npm/bun package manager.
- **PostgreSQL 14+** (local or hosted).
- A modern browser (Chrome, Edge, Firefox or Safari) for the back office and POS.
- Optional: OpenRouter API key for the AI assistant; Tesseract OCR for photo/receipt parsing; SMTP account for email; payment gateway / WhatsApp / Shopify / WooCommerce credentials entered in Settings; 80 mm/58 mm thermal printer, cash drawer or barcode scanner for POS hardware features.

## Support

- Use the **CodeCanyon item support** tab/comments for installation, configuration and bug reports. Include your server environment and exact error text.
- Please read your Envato Market license for what is included: the Regular License covers a single end product, and the Extended License covers a product sold to end users.
- The item includes 6 months of support from the purchase date when support is offered. Customizations and third-party account issues are outside standard item support.

## Third-party credits and licensing

Quokkora POS uses open-source packages (MIT, Apache-2.0, ISC, BSD and MIT-0) and Google Fonts (Geist, SIL OFL 1.1). Full credits and links are in `Documentation/THIRD_PARTY_LICENSES.md`.

All demo product names, customers, suppliers, sales and accounting entries are fictional seed data. No third-party premium assets are included. Do not resell the raw source code as a competing item; customize it for your own store or client project.

---

## Installation & Setup Guide

The complete setup guide follows. It covers a five-minute demo install, clean production install via `/install`, `.env` options, AI assistant and OCR, SMTP and cron, POS hardware, one-command VPS deployment, production checklist, troubleshooting, backups and a command cheat sheet.

## Quick start — demo in 5 minutes

> **Best for:** evaluating Quokkora POS with the included demo store, products, sales and restaurant data.

**Prerequisites:** Bun 1.1+, PostgreSQL 14+ running locally, and this project unzipped in a folder.

```bash
# 1. Go to the project folder
cd quokkora-pos

# 2. Install dependencies
bun install

# 3. Create your environment file and edit DATABASE_URL + AUTH_SECRET
cp .env.example .env

# 4. Create the database tables and load the demo data
bun run setup

# 5. Start Quokkora POS
bun run dev
```

Open **http://localhost:3000/login** and sign in:

| Role | Email | Password |
|---|---|---|
| Administrator | `admin@example.com` | `admin123` |
| Cashier | `cashier@example.com` | `cashier123` |

The demo seeds three stores — **Main Store**, **Downtown Branch** and **Spice Garden Restaurant**. Switch between them from the store selector in the top bar.

> 🚀 **Have a VPS?** You can skip manual server setup with [`deploy.sh`](#12-one-command-vps-deployment-deploysh) — it asks a few questions and automatically deploys Quokkora POS, PostgreSQL, Nginx, HTTPS and OCR to an Ubuntu/Debian server.

> ⚠️ **Before going live:** change the demo passwords, update your business details under **Settings → Company**, and use a strong `AUTH_SECRET`. Better yet, follow [Option B](#option-b--clean-production-install-recommended-for-a-real-store) to install without demo data.

---

## 1. What you need

### Server / computer

| Item | Minimum | Recommended |
|---|---|---|
| CPU | 2 cores | 4+ cores |
| RAM | 2 GB | 4 GB+ |
| Disk | 1 GB free | 5 GB+ free (database, backups, uploads) |
| OS | macOS, Linux, Windows (with WSL2 recommended) | macOS 13+, Ubuntu 22.04+ or similar |

> **Low-RAM machine?** The POS itself is light. Quokkora Assistant runs on OpenRouter, so no AI model runs on the server or your computer — only the API key is needed. See [AI Assistant](#7-ai-assistant-openrouter-optional).

### Software

| Software | Version | Needed for |
|---|---|---|
| **Bun** | 1.1+ (recommended) | Install, build and run commands in this guide |
| **Node.js** | 20.9+ (only if not using Bun) | Next.js 16 runtime fallback |
| **PostgreSQL** | 14+ (16 recommended) | Database |
| **OpenRouter API key** | — | Optional AI assistant (create at openrouter.ai/keys) |
| **Tesseract OCR** | 5.x | Optional image / receipt OCR |
| **Git** | Latest | Getting updates (optional) |

---

## 2. Package contents

```
quokkora-pos/
├── Documentation/
│   ├── documentation.html   # Full help file (also included online)
│   ├── documentation.md     # Editable source of the help file
│   ├── THIRD_PARTY_LICENSES.md
│   └── screenshots/         # Product screens used in the guide
├── prisma/
│   ├── schema.prisma        # Database schema (PostgreSQL)
│   └── seed.ts              # Demo data: roles, stores, products, sales, restaurant menu
├── public/                  # Static assets, PWA files, uploads (public/uploads)
├── scripts/                 # Developer helpers (smoke test, dev token, etc.)
├── src/
│   ├── app/                 # Next.js App Router pages + API routes
│   ├── components/          # UI, POS, Restaurant, Kiosk, shell and charts
│   └── lib/                 # Auth, permissions, pricing, inventory, accounting, AI agent, OCR
├── .env.example             # Environment template
├── CHANGELOG.md             # Release notes
├── deploy.sh                # One-command Ubuntu/Debian VPS deploy script
├── package.json             # Scripts and dependencies
├── README.md                # Project overview
└── SETUP_GUIDE.md           # This guide
```

Inside the running app, the built-in **Docs** area (`/docs`) contains 52 feature guides and troubleshooting articles for daily use. The same content and the full setup guide are available in `Documentation/documentation.html` and online at **https://umerwaqas92.github.io/quokkora-pos/**.

---

## 3. Install prerequisites

### 3.1 Install Bun (recommended)

```bash
# macOS / Linux
curl -fsSL https://bun.sh/install | bash

# Verify
bun --version
```

On Windows, use PowerShell:

```powershell
powershell -c "irm bun.sh/install.ps1 | iex"
```

### 3.2 Install and start PostgreSQL

**macOS (Homebrew):**

```bash
brew install postgresql@16
brew services start postgresql@16
```

**Ubuntu / Debian:**

```bash
sudo apt update
sudo apt install -y postgresql postgresql-contrib
sudo systemctl enable --now postgresql
```

**Windows:** install PostgreSQL from the official installer, remember the `postgres` password, and use a URL such as `postgresql://postgres:YOUR_PASSWORD@localhost:5432/quokkora_pos?schema=public`.

Create a database (or let Prisma create it if your user has permission):

```bash
createdb quokkora_pos
```

Typical local connection strings:

```env
# macOS / Linux (local peer or trust auth, no password)
DATABASE_URL="postgresql://YOUR_USERNAME@localhost:5432/quokkora_pos?schema=public"

# With password (common on Windows / hosted databases)
DATABASE_URL="postgresql://postgres:YOUR_PASSWORD@localhost:5432/quokkora_pos?schema=public"
```

### 3.3 Optional: install OCR tools

You can skip this at first — the POS works without it. The AI assistant uses OpenRouter and only needs `OPENROUTER_API_KEY` in `.env` (no model download needed).

```bash
# macOS
brew install tesseract

# Ubuntu / Debian
sudo apt install -y tesseract-ocr tesseract-ocr-ara tesseract-ocr-fra

# Windows: install Tesseract from the UB Mannheim build.
# If Tesseract is not on PATH, set TESSERACT_PATH in .env to tesseract.exe.
```

---

## 4. Configure `.env`

Copy the template and edit it:

```bash
cp .env.example .env
```

| Variable | Required | Default | What it does |
|---|---|---|---|
| `DATABASE_URL` | **Yes** | — | PostgreSQL connection string. |
| `AUTH_SECRET` | **Yes** | — | Signs session cookies and reset/2FA tokens. Use a long random string in production. |
| `APP_URL` | **Yes** | `http://localhost:3000` | Public base URL used in emails, password-reset links, public receipt/quotation links and cron commands. |
| `CRON_SECRET` | Production | `dev-cron-secret` | Secret for the `/api/cron` scheduler endpoint. Set a random value in production. |
| `OPENROUTER_API_KEY` | For assistant | — | OpenRouter API key for Quokkora Assistant. Get one at openrouter.ai/keys. |
| `OPENROUTER_MODEL` | No | `openrouter/free` | OpenRouter model ID. `openrouter/free` is the free auto-router; `openrouter/auto` or any tool-capable model ID also works. |
| `TESSERACT_PATH` | No | auto-detect | Full path to the Tesseract binary if it is not found automatically. |

**Generate strong secrets:**

```bash
openssl rand -hex 32
```

Use a different value for `AUTH_SECRET` and `CRON_SECRET`.

**Example production `.env`:**

```env
DATABASE_URL="postgresql://quokkora:strong-db-password@localhost:5432/quokkora_pos?schema=public"
AUTH_SECRET="paste-a-64-character-random-hex-string-here"
APP_URL="https://pos.yourdomain.com"
CRON_SECRET="paste-another-random-hex-string-here"

# Optional AI assistant (OpenRouter)
OPENROUTER_API_KEY="sk-or-v1-your-key-here"
OPENROUTER_MODEL="openrouter/free"

# Optional OCR override (only if Tesseract is not found automatically)
# TESSERACT_PATH="/opt/homebrew/bin/tesseract"
```

> **Never commit `.env`** to Git. `.env.example` only contains safe placeholders.

---

## 5. Choose your installation path

### Option A — Demo install

Use this for evaluation, demos or training.

```bash
bun install
bun run setup        # prisma db push + demo seed
bun run dev          # http://localhost:3000
```

What `bun run setup` does:

1. Creates/syncs all database tables (`prisma db push`).
2. Seeds roles and permissions, three stores, terminals, sample products, customers, suppliers, sales, expenses, accounting mappings and a restaurant menu.
3. Creates the demo accounts `admin@example.com` and `cashier@example.com`.

> Re-running the seed on a database that already has data is not recommended. For a clean start, recreate the database and run `bun run setup` again, or use Option B.

### Option B — Clean production install (recommended for a real store)

This gives you an empty, professional installation with **no demo products or sales**.

```bash
# 1. Install dependencies
bun install

# 2. Create the database tables only — do NOT run the demo seed
bun run db:push

# 3. Build and start
bun run build
bun run start
```

Open **http://localhost:3000/install** (or `https://pos.yourdomain.com/install` after deployment) and complete the one-time installation wizard:

1. **Your business** — business name, legal name, email, phone, address, country, currency and timezone.
2. **First store** — store name; creates `MAIN` store and its first till `Counter 1`.
3. **Administrator account** — your name, email and a password of at least 8 characters.
4. **Installation mode** — choose **Single business** for one company, or **SaaS mode** to also enable the workspace admin, plans and tenant records.

The wizard creates the company, first store/terminal, administrator, role permissions, tax groups, units, chart of accounts and posting mappings, fiscal year, languages and payment methods in one transaction.

After it finishes, sign in at `/login` with the administrator account you just created. The installer only runs once.

> Keep the database empty before opening `/install`. If the database already contains a company and a super-admin user (for example after the demo seed), the wizard shows “Quokkora POS is already installed”.

### Running in production

```bash
bun run build
bun run start
```

The server listens on port `3000` by default. Use a process manager and reverse proxy in production — see [One-command VPS deployment](#12-one-command-vps-deployment-deploysh) and the [Production deployment checklist](#13-production-deployment-checklist).

---

## 6. First login and essential settings

### Demo accounts (Option A only)

| Role | Email | Password |
|---|---|---|
| Administrator (super admin) | `admin@example.com` | `admin123` |
| Cashier | `cashier@example.com` | `cashier123` |

### Essential setup checklist

Work through these in order. Most are under **Settings** in the sidebar.

| # | Task | Where to go | Notes |
|---|---|---|---|
| 1 | Change the admin password | Top-right account menu → Profile / Security | Do this first if you used the demo seed. |
| 2 | Set business details, logo and receipt branding | **Settings → Company** and **Settings → Branding** | Logo, favicon, receipt header/footer, accent colour. |
| 3 | Check currency, tax, timezone and formats | **Settings → Company**, **Regional**, **Pricing** | Set default currency symbol, decimals, date format, tax groups. |
| 4 | Add your stores and tills | **Stores** and **Terminals** | Each store gets a short code (e.g. `MAIN`, `DOWN`, `REST`). |
| 5 | Create staff users and roles | **Users** and **Roles** | Assign role permissions carefully; dangerous permissions are flagged. |
| 6 | Configure POS behaviour and receipt | **Settings → POS**, **Receipt** and **Payment Methods** | Layout, receipt width 58/80 mm, cash/card/mobile money. |
| 7 | Add products, categories, units and opening stock | **Products**, **Catalog**, **Inventory** | Or use **Products → Import** / bulk images. |
| 8 | Add customers and suppliers | **Customers**, **Suppliers** | Credit limits, loyalty, opening balances. |
| 9 | Connect email (optional but recommended) | **Settings → Email & SMTP** | Needed for password resets and scheduled reports. |
| 10 | Set up cron (optional) | **Settings → Scheduler** | Runs low-stock alerts, scheduled reports and integrations. |
| 11 | Enable the AI assistant (optional) | **Settings → AI Assistant** | See the next section. |
| 12 | Connect payment gateways (optional) | **Settings → Payment Gateways** | Look below for provider fields and webhook URLs. |
| 13 | Open `System Health` | **System Health** | Confirms database, uploads folder, cron and app health. |

### Connecting payment gateways

Open **Settings → Payment Gateways**, choose a provider, enter its keys, enable it and select **Test** or **Live** mode. Every provider's webhook URL is `/api/webhooks/gateway/<provider>` on your public `APP_URL` (for example `https://your-domain/api/webhooks/gateway/flutterwave`).

| Provider | Fields | Live behavior |
|---|---|---|
| **Stripe** | Publishable key, Secret key, Webhook signing secret | Checkout Session QR/link, polling + signed webhooks, live refunds. |
| **Flutterwave** | Public key, Secret key, Webhook secret hash | Hosted Checkout link QR/link + reference verification polling; test account wired and verified in this build. Some dashboards reject ngrok URLs for webhooks — polling still confirms the payment. |
| **Razorpay** | Key ID, Key secret, Webhook secret | Payment Link QR/link + status polling + webhook signature check. |
| **Paystack** | Public key, Secret key | Transaction initialize + verify polling + webhook signature check. |
| **Mercado Pago** | Public key, Access token | Checkout Preference QR/link + payment search polling. |
| **UPI** | UPI ID (VPA), Payee name, optional API key/secret | Static `upi://` QR with exact amount/reference; staff confirm payment received. |

Kiosk pay-at-kiosk uses the same live Checkout flow for enabled hosted gateways. Stripe refunds are sent live; other providers record a simulated reversal reference until their refund API is connected. See the in-app **Docs → Payment gateways** guide for full details.

> The **Docs** site (`/docs`) has detailed how-to guides for POS, inventory, purchasing, accounting, restaurant, kiosk mode and every report.

---

## 7. AI Assistant (OpenRouter, optional)

Quokkora Assistant is an AI agent powered by OpenRouter. It reads live store data and can create, update, bulk-import and delete records using **only the signed-in user’s permissions and active store**. Prompts and tool results are sent to OpenRouter using the server’s API key.

Open it from **Quokkora Assistant** in the sidebar (`/assistant`) or the orange **Ask Quokkora** floating button on back-office pages (hidden on POS, take-order and kiosk queue screens). The main sidebar auto-collapses on `/assistant` so the chat gets the full workspace.

### 7.1 Create an OpenRouter API key

1. Sign in at [openrouter.ai](https://openrouter.ai) and open **Keys**.
2. Create an API key and add it to `.env`:

```env
OPENROUTER_API_KEY="sk-or-v1-your-key-here"
OPENROUTER_MODEL="openrouter/free"
```

3. Restart the app (`bun run start` or `bun run dev`).

The default `openrouter/free` model is OpenRouter’s free auto-router, which picks a free model that supports tool calling. You can also use `openrouter/auto` or any other tool-capable OpenRouter model ID.

### 7.2 Configure the assistant in the app

Go to **Settings → AI Assistant**:

- **Enable Quokkora Assistant** — shows `/assistant` in the sidebar and the floating button.
- **Model** — leave empty to use `OPENROUTER_MODEL` / `openrouter/free`, or enter an OpenRouter model ID such as `openrouter/auto`.
- **Max steps** — maximum tool calls per question (default 6, max 10).
- **Allow the assistant to change data** — turn off for read-only mode. When on, changes are still limited by the signed-in user’s role and logged to **Audit Log** with actions starting `agent.`.

### 7.3 Speed and model choice

- `openrouter/free` and `openrouter/auto` automatically pick a suitable model, so no model is stored or loaded on your server.
- Free models can be slower or rate-limited during busy periods. If you need more consistent speed, choose a paid tool-capable model ID in **Settings → AI Assistant** or `OPENROUTER_MODEL`.
- Chat and suggestion generation both use the same configured model.

### 7.5 Using the assistant

| You want to… | Example prompt |
|---|---|
| Ask about live data | `Give me this month's profit and loss report` |
| Check stock / prices | `What is the price of Orange Juice 1L? Show me low-stock products.` |
| Bulk add or update products | `Add or update these products: Name \| SKU \| price \| cost \| stock \| category` |
| Bulk add customers | `Add or update these customers: Name \| phone \| email \| credit limit` |
| Adjust stock in bulk | `Adjust stock for these rows: Product name \| qty change \| reason` |
| Create a sale / expense / purchase | `Record an expense of 25 for supplies paid in cash` |
| Delete a record | `Delete product Test Bulk Beta` (requires permission; linked history may be refused) |
| Read a receipt photo | Attach an image with the image button — see the OCR section below |

The assistant’s answer shows small tool chips so you can see exactly what it read or changed. Suggestions on the home chat and follow-ups under each answer are generated from your real store data.

> AI models are not perfect. Complex multi-step actions are more reliable if broken into a couple of messages. The assistant never sees passwords or SMTP secrets and cannot manage users/roles.

### 7.5 Disable the assistant

Turn off **Enable Quokkora Assistant** in **Settings → AI Assistant** (or set `enabled: false` in the assistant config). The rest of the POS continues to work normally if OpenRouter or the API key is unavailable.

---

## 8. OCR photo / receipt scanning (optional)

The assistant can read text from a photo of a receipt, supplier invoice or price list using **Tesseract OCR**, then send the extracted text to the AI model via OpenRouter.

### Install Tesseract

```bash
# macOS
brew install tesseract

# Ubuntu / Debian (English + Arabic + French language data)
sudo apt install -y tesseract-ocr tesseract-ocr-ara tesseract-ocr-fra

# Verify
tesseract --version
tesseract --list-langs
```

On Windows, install Tesseract (UB Mannheim build) and set `TESSERACT_PATH` in `.env` to the full path of `tesseract.exe` if it isn’t on PATH. The app auto-detects Homebrew, `/usr/local/bin`, `/usr/bin` and PATH; `TESSERACT_PATH` overrides the search.

### How to use it

1. Open `/assistant`.
2. Click the **image button** in the composer (left of the message box) and choose a receipt/invoice/price-list photo.
3. Allowed formats: **PNG, JPG, WebP**, up to **8 MB**.
4. Wait a few seconds while the app shows **“Reading text from … with OCR…”**.
5. The OCR text is sent to the AI model and shown in a compact orange **Image OCR · filename** bubble.

Two ways to guide it:

- **No caption:** the model simply summarises what the image contains (items, totals, dates) and is blocked from calling tools or changing records.
- **Type a caption first:** e.g. `Add these products with a 20% margin` or `What is the total on this receipt?`, then attach the image. The caption becomes the instruction, and normal permission-checked tools are available.

> **Privacy:** the image is written to a temporary file, read by Tesseract and deleted immediately. The image itself is not stored by the app; only the extracted OCR text is saved in the conversation history. OCR can make mistakes — review sensitive values before saving them.

If Tesseract is missing, the chat shows a clear error with install guidance instead of failing silently.

---

## 9. Email & SMTP

Outgoing email is configured **inside the app**, not in `.env`.

Go to **Settings → Email & SMTP** and fill in:

| Field | Example | Notes |
|---|---|---|
| SMTP host | `smtp.gmail.com` / `smtp.sendgrid.net` / `mail.yourdomain.com` | Your mail provider’s SMTP server. |
| Port | `587` or `465` | 587 = STARTTLS; 465 = implicit TLS. |
| Username | `you@yourdomain.com` / `apikey` | Usually your full email or provider key name. |
| Password | app password / API key | For Gmail, create an **App Password** (requires 2FA). |
| From address | `Your Store <hello@yourdomain.com>` | Must be allowed by your SMTP provider. |
| Use implicit TLS (SMTPS) | On for port 465 | Off for 587 / 25. |

Click **Save SMTP settings**, then use **Send a test email** and check **Recent outgoing email** on the same page.

Email is used for:

- Password reset links (also set `APP_URL` correctly).
- Email-change confirmations.
- Customer receipts and quotations.
- Scheduled reports.
- Low-stock alerts.

> Your `APP_URL` must be reachable by the people clicking links in those emails (e.g. `https://pos.yourdomain.com`).

---

## 10. Scheduler / automated jobs

Quokkora POS can run scheduled jobs on each tick:

- Low-stock and expiry alerts / notifications.
- Scheduled reports (daily, weekly, monthly) delivered by email.
- Automatic backups (inside the configured time window).
- Loyalty expiry.
- Integration jobs (Shopify / WooCommerce / WhatsApp queues).
- Channel order sync.

### Set the secret

In `.env`:

```env
APP_URL="https://pos.yourdomain.com"
CRON_SECRET="a-long-random-secret"
```

Restart the app after changing `.env`.

### Trigger every minute

Call the `/api/cron` endpoint from any cron service or uptime monitor:

```bash
curl -fsS -X POST \
  -H "x-cron-secret: YOUR_CRON_SECRET" \
  https://pos.yourdomain.com/api/cron
```

A query string also works:

```bash
curl -fsS -X POST "https://pos.yourdomain.com/api/cron?secret=YOUR_CRON_SECRET"
```

**Local testing (development):** calling `POST http://localhost:3000/api/cron` without a secret is tolerated when `NODE_ENV` is not `production`.

Check **Settings → Scheduler** for status, the latest heartbeat, and a manual **Test — run cron now** button (requires the “Change settings” permission). System Health also warns if cron has stopped.

---

## 11. POS hardware and terminals

### Terminals

Each till is a **terminal** under a store. Create terminals under **Terminals** and open the POS for a specific till using its code, for example:

```
https://pos.yourdomain.com/pos?terminal=T1
```

On the same screen you can configure terminal hardware.

### Common hardware

| Device | How to use it |
|---|---|
| **Barcode scanner** | USB/Bluetooth scanners work in keyboard-wedge mode — focus the POS scan field and scan. |
| **Receipt printer** | Configure 58 mm or 80 mm under **Settings → Receipt** and **Settings → POS**; print from the browser print dialog or supported ESC/POS printer setup. |
| **Cash drawer** | Connect to the receipt printer; the drawer opens when configured on the terminal. |
| **Customer display** | Open `/display` on a second screen or tablet and pair it from the POS. |
| **Self-order kiosk** | Open `/kiosk`. |
| **Kiosk order queue** | Open `/kiosk-orders` for staff to manage incoming kiosk orders. |
| **Camera scanner** | Supported on supported browsers for barcode/QR scanning in POS and inventory screens. |
| **Scales** | Configure scale settings under **Settings → Scale** and use barcode/weighed items. |

### Store-specific modes

- **Retail store:** standard POS with shifts optional per store; enable **Shifts required** per store if you want shift gates.
- **Restaurant store:** set the store type to **restaurant** to unlock tables, menu, KDS/KOT, take order and restaurant reports.
- **Offline resilience:** the POS shell and an offline outbox allow you to keep selling through short network drops and sync sales when the connection returns. See `/docs` for the offline sync guide.

---

## 12. One-command VPS deployment (`deploy.sh`)

A simple interactive script deploys the whole app to a fresh cloud VPS — no manual server setup. It works from **macOS**, **Linux** and **Windows (Git Bash or WSL)**.

### What it installs on the VPS

1. **Bun** and system packages.
2. **PostgreSQL** — creates the `quokkora` database user and `quokkora_pos` database.
3. **Nginx** reverse proxy on ports 80/443, with optional **free HTTPS** via Let's Encrypt / Certbot.
4. **Tesseract OCR** with Arabic/French language packs (optional) for receipt/invoice photos.
   (Optional OpenRouter key for Quokkora Assistant is written to `.env`; no extra VPS package is installed.)
5. Uploads your project to `/opt/quokkora-pos`, writes `/opt/quokkora-pos/.env`, runs `bun install`, `db:push`, optional demo seed, and `bun run build`.
6. Creates a **systemd service** (`quokkora-pos`) that restarts automatically.
7. Creates a **systemd timer** (`quokkora-cron.timer`) that calls `/api/cron` every minute for alerts, scheduled reports and queued integrations.
8. Waits until `/login` responds, then prints your URL and next step.

### Requirements

| Where | Requirement |
|---|---|
| Your computer | macOS / Linux terminal, **or Windows with Git Bash or WSL**; `ssh` and `tar` available. |
| VPS OS | **Ubuntu 22.04 / 24.04** or **Debian 12** (fresh server recommended). |
| VPS access | SSH as **root**, or a user with **passwordless sudo**. |
| Network | Inbound TCP **22** (or your SSH port), **80** and **443** open in the VPS firewall/security group. |
| Domain (optional) | For HTTPS, point an `A` record (e.g. `pos.yourdomain.com`) to the VPS IP **before** running. Without a domain the app is served over HTTP at the VPS IP. |
| VPS size | **2 GB RAM minimum** (recommended for the Next.js build and app). Quokkora Assistant uses OpenRouter, so it needs no extra VPS memory. |

### Run it

**macOS / Linux:**

```bash
cd quokkora-pos
chmod +x deploy.sh
./deploy.sh
```

**Windows (Git Bash or WSL):**

```bash
cd /c/path/to/quokkora-pos    # in Git Bash
bash deploy.sh
```

> Use **Git Bash** or **WSL**, not PowerShell/CMD directly (they cannot run `.sh` files). Git for Windows includes `ssh`, `tar` and `openssl`; Windows 10/11 also ships an OpenSSH client. The repository's `.gitattributes` keeps `deploy.sh` with Unix `LF` line endings on Windows.

### What it asks

| Question | Notes |
|---|---|
| VPS IP / hostname | Public IP or DNS name of the server. |
| SSH user / port / private key path | User defaults to `root`, port to `22`; leave key blank to use your default key or SSH agent. `~/.ssh/id_ed25519` works. |
| Domain name | Optional. Leave blank to use the VPS IP over HTTP. |
| HTTPS with Let's Encrypt | Offered when a domain is entered. Requires an email for expiry notices and DNS already pointing at the VPS. |
| App port | Internal port the app listens on; default `3000` (Nginx exposes 80/443). |
| Install mode | **1) Clean** — no demo data, finish at `/install`; **2) Demo** — sample data + `admin@example.com / admin123`. |
| `AUTH_SECRET` / `CRON_SECRET` | Leave blank to generate strong random values, or enter your own (letters, numbers, `. _ ~ + / = -`; minimum 16 / 8 characters). |
| OpenRouter API key (optional) | Enter an OpenRouter key for Quokkora Assistant, or leave blank to skip. Model defaults to `openrouter/free`. |
| Tesseract OCR? | Default yes. Installs OCR packages for image uploads. |
| Deploy now? | Final confirmation before anything is changed. |

### After it finishes

- The script prints your **URL** and whether setup is complete.
- **Clean mode:** open `https://your-domain/install` and complete the one-minute wizard (business, first store, admin account, single business or SaaS mode).
- **Demo mode:** open `/login` and sign in with `admin@example.com / admin123` — change the password immediately.
- **AI assistant:** if an OpenRouter key was entered, open `/assistant` or the orange **Ask Quokkora** button. It is configured via `.env` (`OPENROUTER_API_KEY`, `OPENROUTER_MODEL=openrouter/free`).
- **Email & SMTP:** not set by `deploy.sh` — configure it in the app under **Settings → Email & SMTP** and send a test email.
- **Company, tax, products, branding:** finish in the app under **Settings** and the catalog screens.

### Redeploying / updating

Run `deploy.sh` again against the same VPS. It will:

- Keep your **PostgreSQL database and data** (the demo seed is skipped when data already exists).
- Keep existing files in `public/uploads/` (local uploads are not uploaded and not deleted).
- Overwrite the app code, `.env`, systemd unit and Nginx config, rebuild and restart the service.
- Rotate the database user password automatically and update `.env`.
- **Sessions:** if you leave `AUTH_SECRET` blank, a new value is generated and everyone is signed out. Enter the **same `AUTH_SECRET`** as before (and same `CRON_SECRET` if you use it elsewhere) to keep sessions and secrets stable.
- Your `OPENROUTER_API_KEY` is written to `.env` again; leave it blank to keep the current key.

### Notes and limits

- The script targets **Ubuntu/Debian VPS with systemd**; it is not for shared hosting/cPanel or non-apt Linux distributions.
- It does **not** change firewall rules — make sure ports 22, 80 and 443 are allowed by your VPS provider.
- If HTTPS fails, the app is still live on `http://your-domain`; fix DNS/ports and run `deploy.sh` again (or run `sudo certbot --nginx -d your-domain` on the VPS).
- On a 1–2 GB VPS, skip the AI assistant during setup or add `OPENROUTER_API_KEY` to `.env` later. No AI model runs on the VPS.
- If a non-root SSH user needs a sudo password, the automated run will stop — use `root` SSH or configure passwordless sudo for that user.
- **Logs / status on the VPS:**

```bash
ssh root@YOUR_VPS_IP 'systemctl status quokkora-pos --no-pager'
ssh root@YOUR_VPS_IP 'journalctl -u quokkora-pos -n 80 --no-pager'
ssh root@YOUR_VPS_IP 'systemctl list-timers quokkora-cron.timer --no-pager'
```

- **Manual redeploy without the script** (on the VPS): `cd /opt/quokkora-pos && sudo -u quokkora bun install && sudo -u quokkora bun run db:push && sudo -u quokkora bun run build && systemctl restart quokkora-pos`.

---

## 13. Production deployment checklist

Use this before letting staff or customers use the system.

### Application

- [ ] Run `bun install`, then `bun run build` on the server.
- [ ] Set `APP_URL` to your real HTTPS URL.
- [ ] Set strong, unique values for `AUTH_SECRET` and `CRON_SECRET`.
- [ ] Use a dedicated PostgreSQL user and strong database password; do not expose PostgreSQL to the public internet.
- [ ] Build with `bun run build` and run with `bun run start` under a process manager.
- [ ] Put Nginx, Caddy or another reverse proxy in front for HTTPS; forward port 3000 to localhost.
- [ ] Restrict `public/uploads` permissions to the app user and back it up along with the database.
- [ ] Change all demo passwords or use the clean installer.
- [ ] Confirm `System Health` shows green for database, uploads and cron.

### Process manager examples

**systemd (Linux):**

```ini
[Unit]
Description=Quokkora POS
After=network.target postgresql.service

[Service]
WorkingDirectory=/var/www/quokkora-pos
EnvironmentFile=/var/www/quokkora-pos/.env
ExecStart=/home/YOUR_USER/.bun/bin/bun run start
Restart=always
User=YOUR_USER

[Install]
WantedBy=multi-user.target
```

**pm2:**

```bash
pm2 start "bun run start" --name quokkora-pos
pm2 save
pm2 startup
```

**Caddy reverse proxy example:**

```caddyfile
pos.yourdomain.com {
    reverse_proxy 127.0.0.1:3000
}
```

### Backups

- Take regular **PostgreSQL dumps** (for example `pg_dump`) and keep copies off the server.
- The app also has **Settings → Backup**; use it for in-app backup files and check where they are stored on the server.
- Back up `public/uploads/` (product images, logos, receipts/assets) and your `.env` securely.
- Test restoring a backup before you need it.

### Security notes

- Passwords are hashed with bcrypt; 2FA uses real TOTP codes; sessions use signed cookies.
- Use role permissions to limit what staff can do; dangerous permissions (restore backups, edit scripts, security settings) can be withheld.
- Audit Log records important changes, including every assistant action (`agent.*`).
- `ngrok` or similar tunnels are for testing only — use a proper domain and HTTPS for production.
- The AI assistant sends prompts and tool results to OpenRouter. Keep `OPENROUTER_API_KEY` secret, and turn the assistant off if your business rules do not allow sending store data to a third-party AI provider.

---

## 14. Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `bun: command not found` | Bun is not installed or not on PATH | Re-run the Bun installer, open a new terminal, check `bun --version`. |
| `Can’t reach database server` / Prisma connection error | PostgreSQL is not running or `DATABASE_URL` is wrong | Start PostgreSQL; verify user, password, host and database name in `.env`; test with `psql "$DATABASE_URL"`. |
| Database “already exists” or auth error | Wrong password / local auth method | Use a password in `DATABASE_URL` or create a role matching your OS user. |
| Port 3000 already in use | Another app is using it | Stop the other app, or start with `PORT=3001 bun run start` and update `APP_URL`. |
| `/install` says “already installed” | Database already has a company + super admin (e.g. after demo seed) | Sign in at `/login`, or drop/recreate the database for a clean install. |
| Login redirects back / session lost | `AUTH_SECRET` changed or cookies blocked | Keep `AUTH_SECRET` stable; access via the same host/protocol (`APP_URL`), enable cookies. |
| Assistant says OpenRouter is not ready | Missing/invalid `OPENROUTER_API_KEY`, no internet, or bad model ID | Check `.env` and restart the app, verify the key at openrouter.ai/keys, verify **Settings → AI Assistant**. |
| Assistant is slow or rate-limited | Free models can be busy on OpenRouter | Wait and retry, or choose `openrouter/auto` or another tool-capable model in **Settings → AI Assistant**. |
| OCR upload fails with missing engine | Tesseract not installed or not found | Install Tesseract (`brew install tesseract` / `apt install tesseract-ocr`) or set `TESSERACT_PATH` in `.env`; restart the server. |
| OCR finds no text | Blurry/dark photo, no readable text, unsupported file | Use a sharper, well-lit PNG/JPG/WebP (max 8 MB) with visible text. |
| Emails not sending | SMTP not configured or wrong credentials/port | Check **Settings → Email & SMTP**, send a test email, read **Recent outgoing email**; use an app password where required. |
| Password reset email link points to localhost | `APP_URL` is wrong | Set `APP_URL` to your public URL and restart the app. |
| Cron shows “Not set up” / 401 Unauthorized | No cron hitting `/api/cron` or wrong secret | Schedule the curl command every minute with the same `CRON_SECRET` (header `x-cron-secret` or `?secret=`). |
| Uploaded images missing after deploy | `public/uploads` not persisted / not writable | Mount or preserve `public/uploads`, ensure the app user can write to it. |
| Mobile UI looks cropped | Browser zoom / old cached CSS | Hard-refresh; the top bar, store selector and assistant are responsive down to small phone widths. |

For more troubleshooting articles, open **Docs → Troubleshooting** in the app.

---

## 15. Reset, reinstall and backups

### Reset to a clean database (destructive — deletes all data)

```bash
# Drop and recreate the database (example for local PostgreSQL)
dropdb quokkora_pos
createdb quokkora_pos

# Option A: empty install — open /install in the browser afterwards
bun run db:push

# Option B: demo data again
bun run setup
```

On hosted databases, use your provider’s control panel to recreate the database, then run `bun run db:push` (or restore a backup).

### Re-run the installer

The installer only runs when the database has **no company and no super-admin user**. To reinstall, reset the database as above and open `/install`.

### Backups

- **In-app backups:** **Settings → Backup**.
- **Database dumps:** `pg_dump "$DATABASE_URL" > backup.sql` (restore with `psql "$DATABASE_URL" < backup.sql`).
- **Files:** back up `public/uploads/` and your `.env` separately.

### Demo credentials and security

If you used the demo seed, change `admin@example.com` and `cashier@example.com` passwords or delete the cashier account before production use.

---

## 16. Post-install verification checklist

Walk through this quick smoke test after installation:

- [ ] `/login` loads and you can sign in.
- [ ] Store selector in the top bar lists your stores and switches correctly.
- [ ] Dashboard loads sales/stock widgets without errors.
- [ ] **Products** list loads; create a test product with price and opening stock.
- [ ] **POS** opens, add the product to a cart, take a cash payment and print/verify a receipt.
- [ ] **Sales** shows the new sale; stock decreases.
- [ ] **Customers** and **Suppliers** load.
- [ ] **Settings → Email & SMTP** test email succeeds (if configured).
- [ ] **Settings → Scheduler** shows a heartbeat after your cron/Test button runs.
- [ ] **System Health** is all clear.
- [ ] `/assistant` opens; if `OPENROUTER_API_KEY` is set, status shows the model and tools, and a simple question answers.
- [ ] If Tesseract is installed, attach a receipt photo in `/assistant` and confirm OCR text appears and the model summarises it.
- [ ] Mobile phone: top bar fits with the account avatar, sidebar drawer shows labels, and the chat composer is usable.

---

## 17. Command cheat sheet

| Command | What it does |
|---|---|
| `bun install` | Install dependencies. |
| `bun run dev` | Start development server (hot reload) on port 3000. |
| `bun run build` | Create the production build. |
| `bun run start` | Start the production server. |
| `bun run db:push` | Push the Prisma schema to PostgreSQL (creates/updates tables). |
| `bun run db:generate` | Regenerate Prisma client. |
| `bun run db:seed` | Load demo data (roles, stores, products, sales, restaurant menu). |
| `bun run setup` | `db:push` + `db:seed` for a demo install. |
| `bun run db:studio` | Open Prisma Studio to browse the database. |
| `bun run typecheck` | TypeScript check (`tsc --noEmit`). |
| `bun run smoke` | Hit all app routes with an admin session (server must be running). |
| `bun run token [email]` | Print a development session token for API testing. |
| `curl https://openrouter.ai/api/v1/key -H "Authorization: Bearer $OPENROUTER_API_KEY"` | Check that your OpenRouter key is valid. |
| `tesseract --version` | Confirm OCR is installed. |

---

## Need more help?

- **In-app documentation:** open **Docs** in the sidebar (`/docs`) — feature guides, FAQ, troubleshooting and glossary.
- **System Health:** `/system-health` shows database, uploads, scheduler and other checks.
- **Feature list:** the in-app Docs area (`/docs`) and `README.md`.
- **Help file:** `Documentation/documentation.html` (also online at https://umerwaqas92.github.io/quokkora-pos/).

Thank you for using **Quokkora POS** — happy selling!

---

## Customizing the application

### Brand, colours, icons and landing page
- **Company profile:** Settings → Company profile (business name, legal name, address, phone, email, logo).
- **Branding & theme:** Settings → Branding & theme (accent colour, default theme, favicon upload).
- **Public site text:** edit `src/app/page.tsx` and the landing sections in `src/components/landing/`. These are normal React components; update headings, feature cards, pricing text and contact details, then rebuild.
- **Logo and icons:** replace `public/icon.svg`, `public/icon-192.png`, `public/icon-512.png`, `src/app/favicon.ico` and `src/app/apple-icon.png`, and update the name/short name in `public/manifest.webmanifest` and `src/app/layout.tsx`.
- **Colours and typography:** design tokens live in `src/app/globals.css`; the global font setup is in `src/app/layout.tsx`.

### Store types and modules
- Create or edit stores under **Stores**; choose **Retail** or **Restaurant** to switch on the matching workspace, tables, kitchen tickets and reports.
- Use **Settings → Sidebar modules** to hide modules your business does not need.
- Use **Settings → Plugins** to switch optional modules such as loyalty or the public kiosk on or off.
- Every store has its own stock, sales, shifts, expenses and reports; switch stores from the top bar.

### Users, roles and permissions
- Edit roles and the permission matrix under **Roles**, and assign staff to stores under **Users**.
- The optional "one signed-in device per account" setting and login rate limiting are under **Settings → Security**.
- Every write action is scoped to the active store and checked against the user's permissions on the server.

### Languages and right-to-left support
- Built-in UI locales include English, Arabic (RTL) and French. Manage languages under **Languages** and edit translation keys in the database.
- Store-facing content (product names, categories, legal pages) can be translated per record.

### Payments, WhatsApp and sales channels
- **Settings → Payment Gateways** stores your own keys for Stripe, Flutterwave, Razorpay, Paystack and Mercado Pago, or use UPI QR with manual confirmation. Stripe supports live Checkout and refunds; all gateways use server-side status polling, and webhook endpoints are under `/api/webhooks/gateway/<provider>`.
- **Settings → WhatsApp** configures click-to-chat and Meta Cloud API template sending.
- **Settings → Sales Channels** connects Shopify (Admin API) and WooCommerce (REST API v3) stores, mappings and sync jobs.
- **Settings → AI Assistant** sets the OpenRouter key/model, read-only mode and max steps; OCR requires Tesseract on the server.

### Running behind a sub-path or custom domain
- Set `APP_URL` in `.env` to the public URL (for example `https://pos.example.com`) so emails, receipts, quotations and cron links use the correct domain.
- For production use HTTPS and a process manager (systemd or PM2). Section 13 has an example unit file; `deploy.sh` sets up Nginx, HTTPS, systemd and cron for you.

### Adding a new guide to the in-app docs
- Add an entry to the relevant file in `src/app/(docs)/_docs-data/` and a matching component/route; the docs navigation builds automatically from `DOC_LIST`.
- The static help file in `Documentation/` can be regenerated from Markdown with your preferred converter or edited directly.

---

## License, support and credits

- **License:** This item is sold under the Envato Market license you purchased on CodeCanyon (Regular or Extended). See the license link on your purchase confirmation for the exact terms.
- **Support:** Please use the item's CodeCanyon support/comments tab. Include steps to reproduce, expected/actual behavior and any server log lines. Response times are generally within 1–2 business days (Monday–Friday).
- **Credits:** Open-source package licenses and links, fonts, UI credits and external service links are listed in `Documentation/THIRD_PARTY_LICENSES.md`.
