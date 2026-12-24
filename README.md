# Bharat EMI Card — Full-Stack Fintech Website

**Brand:** BHARAT EMI CARD  
**Tagline:** Making EMI Management Easier.  
**Reference:** https://bharatemic.com/

Complete full-stack web platform built with **Next.js (App Router)**, **TypeScript**, **Tailwind CSS**, and **SQLite (`node:sqlite`)** — designed for transparent EMI shortfall assistance with strict compliance disclosures, role-based access control, secure document uploads, and editable admin configuration.

---

## Brand Assets Used (Exact Originals)
- Official Logo: `public/images/bharat-emi-logo.jpg`
- Official Card Design: `public/images/bharat-emi-card.jpg`

No logo or card artwork was redesigned, recreated, distorted, or replaced. No AEMEKA branding or unverified certifications/approvals are used anywhere.

---

## Quick Start

```powershell
# 1. Copy environment template (recommended)
Copy-Item .env.example .env.local

# 2. Install dependencies (if not already installed)
npm.cmd install

# 3. Run development server
npm.cmd run dev
```

For production:
```powershell
npm.cmd run build
npm.cmd start
```

Open `http://localhost:3000`.

---

## Default Bootstrap Admin Login (Local / Initial Setup)
- **URL:** `/admin/login`
- **Email:** `admin@bharatemic.com` (or `ADMIN_BOOTSTRAP_EMAIL` in `.env.local`)
- **Password:** `ChangeMe@2026!` (or `ADMIN_BOOTSTRAP_PASSWORD` in `.env.local`)

> **Important:** Change the default password immediately via the **Change Password** button inside `/admin`, and set a strong `SESSION_SECRET` plus `COOKIE_SECURE=true` before public HTTPS deployment.

---

## Complete Page Inventory (16 Public Pages + Portals)
1. `/` — Home
2. `/about` — About Us
3. `/how-it-works` — How It Works (exact 7-step business model + non-auto-pay / non-CIBIL disclosures)
4. `/features` — Features & Benefits (all 8 cards)
5. `/eligibility` — Eligibility (admin-configurable from DB)
6. `/pricing` — Pricing & Charges (admin-configurable: default ₹900 / ₹1,00,000 bracket, 0% proposed interest)
7. `/calculator` — Interactive EMI Shortfall Calculator
8. `/apply` — 7-Step Online Application Form + Document Upload + OTP + CAPTCHA
9. `/status` — Check Application Status (App ID + Mobile + OTP verification)
10. `/card` — Bharat EMI Card Info Page (exact supplied design)
11. `/faq` — Searchable & Filterable FAQ (admin-editable from DB)
12. `/terms` — Terms & Conditions (14 sections, marked for legal review)
13. `/privacy` — Privacy Policy (9 sections, DPDP Act aligned)
14. `/refund-policy` — Refund & Cancellation Policy (admin-configurable from DB)
15. `/contact` — Contact Us (working DB form + WhatsApp hook + grievance details)
16. `/grievance` — Grievance Redressal (register complaint + tracking + escalation matrix)

### Authenticated Portals
- `/login`, `/register`, `/dashboard` — Customer Auth & 10-section Dashboard
- `/admin/login`, `/admin` — Admin Console with RBAC, Application Review, Card Issuance, CMS/Fees/FAQs, Grievances/Support/Contacts, CSV Export, Audit Logs, and SQLite Backups

---

## Pending External Integrations (Pre-Launch Checklist)
The Admin Overview displays live readiness status for each integration:
1. **SMTP Email Notifications** (`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`) — acknowledgements are currently logged in DB as `pending_smtp_config`.
2. **SMS / OTP Gateway** (`SMS_PROVIDER`, `SMS_API_KEY`, `SMS_SENDER_ID`) — OTP currently runs in explicit local sandbox preview mode.
3. **External CAPTCHA (Optional)** (`TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET_KEY`) — built-in server-signed math challenge + honeypot is active by default.
4. **Payment Gateway** (`PAYMENT_GATEWAY_PROVIDER`, `PAYMENT_GATEWAY_KEY_ID`, `PAYMENT_GATEWAY_KEY_SECRET`) — no online fee collection occurs until configured.
5. **Legal & Corporate Details** — replace `[Placeholder]` entity name, CIN, address, support phone, WhatsApp number, and Grievance Officer details from **Admin → Website Content & Fees**.
6. **Legal Review** — review `/terms`, `/privacy`, and `/refund-policy` with Indian legal counsel before launch.
