# SalesPulse
 
**Telegram Sales Assistant & Analytics Dashboard**
 
A Telegram bot that lets customers browse products and place orders through a guided chat, with n8n handling the automation, Supabase storing the data, and an admin dashboard showing sales metrics. A weekly sales report is also emailed automatically.
 
Built by a 5-person team for the **DEPI AI Automation with n8n** track.
 
## Project Infographic

![SalesPulse Infographic](Sales-PulseInfographic/SalesPulse_Infographic.png)

---
 
## Features
 
- **Product browsing** – customers see active products and live prices in Telegram, pulled from Supabase.
- **Guided ordering** – add one or more products with quantities, review the summary, confirm. No human needed.
- **Multi-item orders** – a single order can contain several products, stored as line items.
- **Customer tracking** – customers are identified by Telegram user ID, so repeat chats link to the same record.
- **Discount rules** – simple, non-stacking rules (large order / returning customer). Only the highest eligible discount applies.
- **Order cancellation** – cancelled orders are recorded and excluded from sales totals.
- **Admin dashboard** – protected login with sales and order metrics.
- **Weekly email report** – a scheduled workflow summarizes the week's sales from Supabase and sends it by email.
- **Central error logging** – every workflow failure is saved to Supabase for debugging (no secrets logged).
## Architecture
 
```
Telegram  ──►  n8n workflows  ──►  Supabase (Postgres + Auth)  ◄──  Admin Dashboard
   ▲               │    │                                                │
   └───────────────┘    └──► Weekly report email           reads metrics via WF3 / secure access
      replies
```
 
| Layer | Tool | Role |
| --- | --- | --- |
| Customer interface | Telegram Bot | Buttons and guided chat for browsing and ordering |
| Automation | n8n | Receives events, validates input, applies rules, saves data, sends replies and reports |
| Database | Supabase | Stores products, customers, orders, order items, and error logs |
| Admin interface | Dashboard website | Login, summary cards, tables, charts |
| Reporting | Email (sent from n8n) | Weekly sales summary delivered to the admin |
 
## n8n Workflows
 
| Workflow | Trigger | What it does |
| --- | --- | --- |
| **WF1 – Telegram Menu & Products** | Telegram Trigger | Handles menu/buttons, fetches active products, shows details, creates/identifies the customer |
| **WF2 – Process & Save Order** | Called from WF1 | Validates products and quantities, reads prices and customer history, calculates discount, asks for confirmation, saves the order and its items, sends the receipt |
| **WF3 – Dashboard Metrics** | Authenticated webhook | Validates the request, aggregates sales/order metrics, returns dashboard data |
| **WF4 – Central Error Logging** | Error Trigger | Captures workflow name, execution ID, failed node, error message, timestamp, and execution URL, then inserts a row into `error_log` |
| **WF5 – Weekly Report** | Schedule Trigger (weekly) | Queries Supabase for the past week's sales and orders, builds a summary, and sends it by email |
 
WF4 is set as the **Error Workflow** for all workflows.
 
### Workflow Screenshots
 
#### WF1 – Telegram Menu & Products
![WF1 – Telegram Menu & Products](docs/screenshots/wf1-telegram-menu-products.png)
 
#### WF2 – Process & Save Order
![WF2 – Process & Save Order](docs/screenshots/wf2-process-save-order-1.png)

![WF2 – Process & Save Order](docs/screenshots/wf2-process-save-order-2.png)
 
#### WF3 – Dashboard Metrics
![WF3 – Dashboard Metrics](docs/screenshots/wf3-dashboard-metrics.png)
 
#### WF4 – Central Error Logging
![WF4 – Central Error Logging](docs/screenshots/wf4-error-logging.png)
 
#### WF5 – Weekly Report
![WF5 – Weekly Report](docs/screenshots/wf5-weekly-report.png)
 
## Database
 
Supabase (Postgres). Core tables:
 
| Table | Purpose |
| --- | --- |
| `products` | Product catalog shown in Telegram (capped at 20 products) |
| `customers` | One record per Telegram user (`telegram_user_id` is unique) |
| `orders` | One record per order: customer, status, subtotal, discount amount, and final total |
| `order_items` | The products and quantities in each order (one row per product in an order), linked to `orders` and `products` |
| `error_log` | Workflow failures for troubleshooting |
 
 
**Data rules**
 
- Telegram user ID is the stable customer identifier.
- Money is stored as numeric values; item prices and totals are always calculated from the current database price, never from text sent by the customer.
- Order statuses: `pending`, `confirmed`, `cancelled`.
- Dashboard sales only count `confirmed` orders.
## Discount Rules
 
Only the single highest eligible discount is applied (no stacking).
 
| Rule | Condition | Discount |
| --- | --- | --- |
| Large order | Subtotal ≥ EGP 3,000 | 10% |
| Returning customer | Confirmed purchase in the previous 12 months | 5% |
 
## Dashboard Metrics
 
- Total sales (confirmed orders only, selected date range)
- Confirmed order count
- Top products (by quantity or revenue, labelled)
- Discount value given
- Returning customers
- Recent orders and products tables
![Dashboard screenshot](docs/images/dashboard.png)
 
## Getting Started
 
### Prerequisites
 
- An [n8n](https://n8n.io) instance (cloud or self-hosted)
- A [Supabase](https://supabase.com) project
- A Telegram bot token from [@BotFather](https://t.me/BotFather)
- An email account/SMTP credentials for the weekly report (WF5)
### Setup
 
1. **Database** – create the tables in Supabase using the SQL in [`/database`](./database) and insert the sample products.
2. **Telegram bot** – create a bot with BotFather and copy the token.
3. **n8n credentials** – add the Telegram bot token, Supabase credentials, and email credentials in n8n's credential manager.
4. **Import workflows** – import the JSON files from [`/workflows`](./workflows) (WF1–WF5).
5. **Error workflow** – set WF4 as the Error Workflow in the settings of the other workflows.
6. **Weekly report** – set the recipient email address and schedule in WF5.
7. **Activate** the workflows.
8. **Dashboard** – configure the environment variables below, then run it locally or deploy.
### Environment Variables (Dashboard)
 
```env
SUPABASE_URL=your-project-url
SUPABASE_ANON_KEY=your-anon-key
N8N_METRICS_WEBHOOK_URL=your-wf3-webhook-url
```
 
> ⚠️ **Never** put the Supabase service-role key or the Telegram bot token in browser-side code or commit them to this repo.
 
## Project Structure
 
```
salespulse/
├── workflows/     # n8n workflow exports (WF1–WF5)
├── database/      # SQL schema and sample data
├── dashboard/     # Admin dashboard website
├── docs/          # Diagrams, screenshots, project documentation
└── README.md
```
 
## Testing
 
Test checklist covers: new/returning customers, invalid quantities (0, negative, non-numeric), discount thresholds, confirm/cancel flows, inactive products, Supabase failures, dashboard totals, unauthenticated access, and weekly report delivery. Results are in [`/docs`](./docs).
 
## Known Limitations
 
- No payment processing, delivery integration, or inventory sync.
- Customer interest / "did not buy" tracking is not part of the built system; the database only records cancelled orders.
- If Supabase is down, WF4 can't write to `error_log`.
- Uses fictional sample data only.
## Future Improvements
 
- Customer interest tracking and "interested but did not buy" funnel metrics
- AI-assisted product recommendations
- Payment and delivery integration
## Team
 
| Member | Role |
| --- | --- |
| Mohamed Ayman | Database & weekly report(WF5) |
| Mahmoud Metwaly | Telegram & Product Workflow (WF1) |
| Rewan Adel | Order & Discount Workflow (WF2) |
| Mazen Elmahy | Error Handling & Automation (WF4) |
| Mohab Mosaad | Dashboard & web UI (WF3) |
 
