# Kiyaara

[![CI](https://github.com/SangitaZare/kiyaara-ecommerce/actions/workflows/ci.yml/badge.svg)](https://github.com/SangitaZare/kiyaara-ecommerce/actions/workflows/ci.yml)

A full-stack e-commerce application — a customer storefront, a separate staff admin panel,
and an AI shopping assistant over the catalogue.

![.NET 10](https://img.shields.io/badge/.NET-10-512BD4)
![Angular 21](https://img.shields.io/badge/Angular-21-DD0031)
![SQL Server](https://img.shields.io/badge/SQL%20Server-EF%20Core-CC2927)
![Gemini](https://img.shields.io/badge/AI-Gemini%20API-4285F4)

![Storefront: product grid with filters, sort and the Ask Kiyaara assistant button](docs/screenshots/shop.png)

| Customer order tracking | Admin dashboard |
|---|---|
| ![My orders page showing a shipped order with a Placed, Packed, Shipped, Delivered progress bar](docs/screenshots/my-orders.png) | ![Admin dashboard with today's orders, stock health and products that need restocking](docs/screenshots/admin-dashboard.png) |

<sub>Screenshots use the seeded demo data; the people are fictional. The Ask Kiyaara assistant needs a Gemini API key to answer, so it is not shown answering here.</sub>

## Problem it solves

A small fashion shop needs more than a product list: customers want to browse, save favourites, pay a clear delivery charge and
follow their order, while the owner needs to manage products and move orders through packing and shipping with rules that stop an
order going backwards. Kiyaara covers both sides, plus an assistant that answers shopping questions from the live catalogue and
from the signed-in customer's own orders instead of replying from a fixed script.

## Tech stack

| Layer | Technology |
|---|---|
| **Backend** | ASP.NET Core Web API on .NET 10, custom request-logging middleware, explicit CORS policy, rate limiting, Swagger |
| **Data** | SQL Server with Entity Framework Core and migrations |
| **Auth** | JWT bearer tokens, customer and admin roles, hashed passwords and reset tokens |
| **Frontend** | Angular 21, TypeScript, Angular Material |
| **AI** | Google Gemini through a hand-written client, with tool calling and streamed answers |
| **Email** | MailKit (SMTP), or console output when SMTP is not configured |
| **Testing** | xUnit with in-memory SQLite, Vitest for the frontend |

## Architecture

```mermaid
flowchart LR
    SF["Angular storefront<br/>shop, bag, checkout, account"] -- "HTTPS + JWT" --> API
    AD["Angular admin panel<br/>products, orders, dashboard"] -- "HTTPS + admin JWT" --> API
    subgraph Backend["ASP.NET Core API"]
        API["Middleware: logging, CORS, rate limits<br/>Controllers"] --> SVC["Services<br/>email, notifications, photos, tokens"]
        API --> ASST["Assistant<br/>Gemini client + 4 tools"]
    end
    API --> DB[("SQL Server<br/>EF Core")]
    ASST --> DB
    ASST -- "tool calling" --> GEM["Gemini API"]
```

## Storefront

Browse by gender, product detail pages, bag, wishlist, checkout and order confirmation.
Customers register, sign in, reset a forgotten password, and review their own orders and
profile under `account/`.

## Admin

A separate login at `admin/login`, gated behind a staff role:

| Section | What it does |
|---|---|
| Dashboard | Order and sales summary |
| Orders | List, detail view and status changes |
| Products | Create and edit, with photo upload |

## AI assistant

`Assistant/GeminiLlmClient.cs` answers questions against the live catalogue — searching
products and summarising orders rather than replying from a fixed script.

## Under the hood

- **Custom middleware** — `RequestLoggingMiddleware` plus extension methods that keep
  `Program.cs` readable, the original point of the exercise
- **Explicit CORS policy**, so the Angular client on another origin can reach the API
- **JWT auth with role separation** between customers and staff
- **EF Core migrations** — schema versioned across products, customers, roles and orders
- **Services** for email (MailKit/SMTP), order notification, photo storage and tokens
- **Seeded demo data**, so the app has a populated catalogue on first run

## Layout

```
kiyaara-ecommerce/
├─ backend/     ASP.NET Core Web API
│  ├─ Assistant/   Gemini client and types
│  ├─ Middleware/  request logging, pipeline extensions
│  ├─ Services/    email, notifications, photo storage, tokens
│  └─ Data/        DbContext, seeders
└─ frontend/    Angular — pages/ for the storefront, admin/ for staff
```

## Run

```bash
# backend  →  https://localhost:7001
cd backend && dotnet run

# frontend →  http://localhost:4200
cd frontend && npm install && npm start
```

The assistant needs a Gemini API key in configuration — set it with
`dotnet user-secrets` rather than committing it.

## Demo logins

Development only: the API creates these accounts on its first start when `ASPNETCORE_ENVIRONMENT` is `Development`, and never in other
environments.

| Who | Email | Password |
|---|---|---|
| Customer | `priya@example.com` | `Kiyaara123` |
| Admin (staff) | `admin@kiyaara.com` | `Admin2026` |

The admin panel is at `/admin/login`. Without a Gemini key the rest of the app works, and only the assistant reports an error.

## Configuration

| Setting | Purpose |
|---|---|
| `ConnectionStrings:Kiyaara` | SQL Server connection string (LocalDB by default). Migrations run on start. |
| `Jwt:Key` | Token signing key. The demo key in `appsettings*.json` is for Development only: **outside Development the API refuses to start** if the key comes from a file in the repository (`JwtKeyGuard`). Set a private one of 32+ characters, for example `Jwt__Key`. |
| `Cors:AllowedOrigins` | Web addresses allowed to call the API. |
| `Gemini:ApiKey` | Needed only for the AI assistant. Use `dotnet user-secrets set "Gemini:ApiKey" "<your key>"` from `backend/`. |
| `Smtp` | Optional. Without it, emails (password reset, order updates) are printed to the console. |

## API overview

| Group | Endpoints |
|---|---|
| **Auth** | `POST /api/auth/register`, `login`, `forgot-password`, `reset-password`, `change-password`; `GET`, `PUT /api/auth/me` |
| **Products** | `GET /api/products`, `GET /api/products/{id}`, `GET /api/products/search`; admin only: `POST`, `PUT`, `DELETE`, `POST /api/products/photo` |
| **Orders** | `POST /api/orders` (checkout), `GET /api/orders/mine`, `GET /api/orders/{id}`, `PUT /api/orders/{id}/cancel`; admin only: `GET /api/orders`, `PUT /api/orders/{id}/status` |
| **Store** | `GET /api/store/delivery` (the delivery rule) |
| **Dashboard** | `GET /api/dashboard/summary` (admin only) |
| **Assistant** | `POST /api/assistant/chat`, `POST /api/assistant/chat/stream` (signed-in users, server-sent events) |

Swagger UI is available in Development.

## Tests

| What | How | Size |
|---|---|---|
| **Backend** | `dotnet test tests/Kiyaara.Api.Tests` | 70 tests, against an in-memory SQLite database, so no SQL Server is needed |
| **Frontend** | `npm test -- --watch=false` from `frontend/` | 28 tests |

## Design decisions

- **The assistant answers from tools, not from memory.** The model can call `search_products`, `get_product`, `list_my_orders` and
  `get_my_order`, so its answers come from the live catalogue and the signed-in customer's own orders. It needs a login, so strangers
  cannot spend your API quota.
- **The delivery charge lives in one class.** `DeliveryRules` is used by checkout and by the assistant's text, so the two can never
  disagree (free from ₹999, otherwise ₹79).
- **Order status only moves forward.** `Placed → Packed → Shipped → Delivered` (the admin may jump ahead, never back), cancel is
  allowed only before shipping, and each change is recorded in the order's history.
- **The demo signing key cannot be used outside Development.** `JwtKeyGuard` stops the API from starting if the key is read from a
  file in the repository, so a real deployment has to supply its own.
- **It began as a Day 17 exercise** on custom middleware and CORS. The request-logging middleware and the explicit CORS policy are
  still at its core.

## Roadmap and known limits

- **No payment gateway:** checkout lets the customer choose Cash on delivery or UPI and records the choice, but no payment is processed.
- **The bag and wishlist live in the browser** (local storage), so they do not follow a customer to another device.
- **The assistant needs a Gemini API key** and an internet connection.
- **Not deployed:** there is no live demo yet. It runs locally with SQL Server LocalDB.
