<div align="center">

# 💳 SubTrack — Subscription Intelligence Platform

### *Stop Losing Money to Hidden Charges*

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15%2B-336791?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Express.js](https://img.shields.io/badge/Express.js-4.x-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![Supabase](https://img.shields.io/badge/Supabase-Database-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com/)
[![Chart.js](https://img.shields.io/badge/Chart.js-4.x-FF6384?logo=chart.js&logoColor=white)](https://www.chartjs.org/)

<br/>

A full-stack subscription management system that tracks recurring payments, **automatically detects hidden charges** (price hikes, duplicate billing, unexpected fees), generates smart alerts, and provides real-time spending analytics — all powered by PostgreSQL triggers and stored procedures.

<br/>

[Features](#-features) •
[Architecture](#-architecture) •
[Quick Start](#-quick-start) •
[API Reference](#-api-reference) •
[Database Design](#-database-design) •
[License](#-license)

</div>

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 🔐 Authentication & Security
- JWT-based register / login with **bcrypt** password hashing
- **Helmet** HTTP security headers
- **Rate limiting** — 100 req/15 min (API), 20 req/15 min (auth)
- Input validation via **express-validator** on all write endpoints

</td>
<td width="50%">

### 📊 Analytics & Insights
- Interactive **Chart.js** dashboards (line + doughnut charts)
- Monthly spending trend analysis
- Category-wise spending breakdown
- Exportable monthly billing reports

</td>
</tr>
<tr>
<td width="50%">

### 🔍 Hidden Charge Detection
- **Price increase** detection via database triggers
- **Duplicate charge** flagging (same subscription, same period)
- **Unexpected fee** tracking
- One-click charge resolution workflow

</td>
<td width="50%">

### 🔔 Smart Alerts System
- Automated **renewal reminders** (7-day lookahead via `node-cron`)
- **Overcharge** and **duplicate** notifications
- Severity levels: `info` · `warning` · `critical`
- Bulk mark-as-read support

</td>
</tr>
<tr>
<td width="50%">

### 💰 Subscription Management
- Full CRUD with status lifecycle: `active` → `paused` → `cancelled` → `expired`
- Auto-renew toggle per subscription
- **Price history** tracking with audit trail
- 50+ pre-configured service plans (Netflix, Spotify, ChatGPT, etc.)

</td>
<td width="50%">

### 📒 Transaction Ledger
- Manual + auto-generated billing transactions
- Payment method tracking (Visa, Mastercard, etc.)
- Monthly reports with period-based filtering
- Reference number tracking for dispute support

</td>
</tr>
</table>

---

## 🏗 Architecture

```
SubTrack/
│
├── 🖥  frontend/                 # Vanilla HTML/CSS/JS client
│   ├── css/style.css             # Design system (Inter + Space Grotesk)
│   ├── js/app.js                 # API client, auth, toast notifications
│   ├── index.html                # Auth page (login / register)
│   ├── dashboard.html            # Main dashboard with stats overview
│   ├── subscriptions.html        # Subscription CRUD interface
│   ├── transactions.html         # Transaction ledger view
│   ├── hidden-charges.html       # Detected hidden charges panel
│   ├── alerts.html               # Smart alerts center
│   ├── analytics.html            # Chart.js analytics dashboard
│   ├── add-subscription.html     # New subscription form
│   ├── add-transaction.html      # Manual transaction entry
│   ├── add-hidden-charge.html    # Report a hidden charge
│   └── add-alert.html            # Create custom alert
│
├── ⚙️  backend/                   # Node.js / Express REST API
│   ├── config/                   # Database connection pool
│   ├── controllers/
│   │   ├── authController.js     # Register, login, session
│   │   ├── subscriptionController.js  # Subscription CRUD + plans
│   │   └── dataController.js     # Transactions, alerts, charges, analytics
│   ├── middleware/
│   │   ├── auth.js               # JWT verification middleware
│   │   └── validate.js           # express-validator rule sets
│   ├── models/                   # PostgreSQL query models
│   ├── routes/index.js           # Centralized route definitions
│   ├── server.js                 # App entry point + cron scheduler
│   └── vercel.json               # Vercel deployment config
│
└── 🗄  database/                  # PostgreSQL / Supabase
    ├── schema.sql                # 8 tables with FK relationships
    ├── sample_data.sql           # Demo data (users, subscriptions, charges)
    ├── triggers.sql              # 4 automatic triggers
    └── stored_procedures.sql     # 6 stored procedures
```

---

## 🛠 Tech Stack

| Layer | Technology | Purpose |
|:------|:-----------|:--------|
| **Runtime** | Node.js 18+ | Server-side JavaScript |
| **Framework** | Express 4 | REST API routing & middleware |
| **Database** | PostgreSQL 15 (Supabase) | Relational data with triggers & stored procs |
| **Authentication** | JWT + bcryptjs | Stateless auth with hashed passwords |
| **Security** | helmet, express-rate-limit | HTTP hardening & DDoS protection |
| **Validation** | express-validator | Request payload sanitization |
| **Charts** | Chart.js 4 | Interactive spending visualizations |
| **Icons** | Bootstrap Icons | UI iconography |
| **Fonts** | Inter + Space Grotesk | Modern typography system |
| **Scheduling** | node-cron | Daily automated renewal alert generation |
| **Deployment** | Vercel | Serverless-ready with `vercel.json` config |

---

## 🚀 Quick Start

### Prerequisites

| Requirement | Version |
|:------------|:--------|
| Node.js | v18 or higher |
| npm | v9+ (bundled with Node.js) |
| PostgreSQL | 15+ (or a free [Supabase](https://supabase.com) project) |

### 1️⃣ Clone & Install

```bash
git clone https://github.com/<your-username>/SubTrack-Subscription-Intelligence.git
cd SubTrack-Subscription-Intelligence
cd backend
npm install
```

### 2️⃣ Configure Environment

Create `backend/.env`:

```env
DATABASE_URL=postgresql://<user>:<password>@<host>:6543/postgres
JWT_SECRET=your_super_secret_key_here
JWT_EXPIRES_IN=7d
PORT=5001
CLIENT_URL=*
```

> **💡 Supabase users:** Find your connection string under **Project Settings → Database → Connection string → URI**

### 3️⃣ Initialize Database

Run these SQL files **in order** via the Supabase SQL Editor or any PostgreSQL client:

| Step | File | Description |
|:----:|:-----|:------------|
| 1 | `database/schema.sql` | Creates all 8 tables with constraints & indexes |
| 2 | `database/sample_data.sql` | Inserts demo user, subscriptions, transactions |
| 3 | `database/triggers.sql` | Installs 4 automatic trigger functions |
| 4 | `database/stored_procedures.sql` | Creates 6 stored procedures |

### 4️⃣ Start the Server

```bash
# Production
npm start

# Development (with auto-reload)
npm run dev
```

The app will be available at **http://localhost:5001** 🎉

### 5️⃣ Demo Login

Pre-loaded demo credentials from the `sample_data.sql` database:

| Field | Value |
|:------|:------|
| **Email** | `ali@example.com` |
| **Password** | `Password123!` |

> These credentials are pre-filled on the login page for quick testing.

---

## 📡 API Reference

All endpoints are prefixed with `/api` and require a `Bearer <token>` header (except auth routes).

### Authentication

| Method | Endpoint | Description |
|:-------|:---------|:------------|
| `POST` | `/api/auth/register` | Create a new account |
| `POST` | `/api/auth/login` | Sign in & receive JWT |
| `GET` | `/api/auth/me` | Get current user profile |

### Subscriptions

| Method | Endpoint | Description |
|:-------|:---------|:------------|
| `GET` | `/api/subscriptions/plans` | List all available service plans |
| `GET` | `/api/subscriptions` | Get user's subscriptions |
| `GET` | `/api/subscriptions/:id` | Get a specific subscription |
| `POST` | `/api/subscriptions` | Create a new subscription |
| `PATCH` | `/api/subscriptions/:id` | Update subscription details |
| `DELETE` | `/api/subscriptions/:id` | Cancel a subscription |
| `GET` | `/api/subscriptions/:id/price-history` | View price change history |

### Transactions

| Method | Endpoint | Description |
|:-------|:---------|:------------|
| `GET` | `/api/transactions` | List all transactions |
| `POST` | `/api/transactions` | Record a manual transaction |
| `POST` | `/api/transactions/generate` | Auto-generate billing transaction |
| `GET` | `/api/transactions/report` | Monthly billing report |
| `GET` | `/api/transactions/analytics` | Spending analytics data |

### Hidden Charges

| Method | Endpoint | Description |
|:-------|:---------|:------------|
| `GET` | `/api/hidden-charges` | List detected hidden charges |
| `POST` | `/api/hidden-charges` | Report a new hidden charge |
| `PATCH` | `/api/hidden-charges/:id/resolve` | Mark charge as resolved |

### Alerts

| Method | Endpoint | Description |
|:-------|:---------|:------------|
| `GET` | `/api/alerts` | List all alerts |
| `POST` | `/api/alerts` | Create a custom alert |
| `PATCH` | `/api/alerts/read-all` | Mark all alerts as read |
| `PATCH` | `/api/alerts/:id/read` | Mark a single alert as read |
| `POST` | `/api/alerts/generate-renewals` | Trigger renewal alert generation |

---

## 🗄 Database Design

### Entity-Relationship Overview

```
┌──────────┐     ┌───────────────┐     ┌──────────────┐
│  users   │────▶│ subscriptions │────▶│ transactions │
│          │     │               │────▶│              │
└──────────┘     └───────────────┘     └──────────────┘
     │                  │                     │
     │                  ├────▶ hidden_charges ◀┘
     │                  │
     │                  └────▶ price_history
     │
     └─────────▶ alerts
                    
┌────────────┐     ┌─────────┐
│ categories │────▶│  plans  │────▶ subscriptions
└────────────┘     └─────────┘
```

### Tables (8 Total)

| Table | Purpose | Key Columns |
|:------|:--------|:------------|
| `users` | User accounts | email, password_hash, currency |
| `categories` | Subscription categories | name, icon, color_hex |
| `plans` | Pre-defined service plans | service_name, billing_cycle, base_price |
| `subscriptions` | User's active subscriptions | status, amount, next_billing_date, auto_renew |
| `transactions` | Payment records | amount, payment_method, reference_no |
| `hidden_charges` | Detected anomalies | charge_type, expected_amount, actual_amount |
| `alerts` | Notifications | alert_type, severity, is_read |
| `price_history` | Subscription price audit trail | old_amount, new_amount, changed_by |

### Triggers (4)

| Trigger | Fires On | Action |
|:--------|:---------|:-------|
| Price Change Detection | `UPDATE` on subscriptions | Logs to `price_history` + creates alert when amount changes |
| Duplicate Charge Flagging | `INSERT` on transactions | Flags if same subscription billed twice in same period |
| Billing Date Advancement | `INSERT` on transactions | Advances `next_billing_date` after successful payment |
| Alert Cleanup | `UPDATE` on subscriptions | Dismisses pending alerts when subscription is cancelled |

### Stored Procedures (6)

| Procedure | Purpose |
|:----------|:--------|
| `get_monthly_report()` | Aggregate spending by month |
| `generate_renewal_alerts()` | Create alerts for upcoming renewals |
| `check_expired_subscriptions()` | Auto-expire past-due subscriptions |
| `get_spending_by_category()` | Category-wise spending breakdown |
| `get_subscription_summary()` | Dashboard summary statistics |
| `detect_price_changes()` | Scan for undocumented price changes |

---

## 🔒 Security Features

| Feature | Implementation |
|:--------|:---------------|
| **Password Hashing** | bcrypt with 10 salt rounds |
| **Token Auth** | JWT with configurable expiry (default: 7 days) |
| **HTTP Hardening** | Helmet.js (X-Frame-Options, HSTS, CSP, etc.) |
| **Rate Limiting** | 100 req/15min (API) · 20 req/15min (auth) |
| **Input Validation** | express-validator on all POST/PATCH/DELETE endpoints |
| **SQL Injection Prevention** | Parameterized queries via `pg` driver |
| **CORS** | Configurable origin whitelist |

---

## 📂 Environment Variables

| Variable | Required | Default | Description |
|:---------|:--------:|:--------|:------------|
| `DATABASE_URL` | ✅ | — | PostgreSQL connection string |
| `JWT_SECRET` | ✅ | — | Secret key for signing JWTs |
| `JWT_EXPIRES_IN` | ❌ | `7d` | Token expiration duration |
| `PORT` | ❌ | `5000` | Server port |
| `CLIENT_URL` | ❌ | `*` | Allowed CORS origin |

---

## 🤝 Contributing

1. **Fork** this repository
2. **Create** a feature branch: `git checkout -b feature/amazing-feature`
3. **Commit** your changes: `git commit -m 'Add amazing feature'`
4. **Push** to the branch: `git push origin feature/amazing-feature`
5. **Open** a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Built with ❤️ for smarter subscription management**

*SubTrack — Subscription Intelligence Platform*

</div>
