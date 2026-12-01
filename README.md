# Noryx — E-Commerce Operations Platform

[![CI](https://github.com/rpath97/commerce-operations-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/rpath97/commerce-operations-platform/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/badge/TypeScript-Full--Stack-informational)
![React](https://img.shields.io/badge/Frontend-React-informational)
![Node.js](https://img.shields.io/badge/Backend-Node.js-informational)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-informational)

**Full-stack commerce platform combining a customer storefront with an operations/admin console for catalogue, inventory, orders, promotions and analytics.**

**[Live Demo](https://commerce-operations-platform.onrender.com)** · [Architecture](docs/ARCHITECTURE.md) · [API](docs/API.md) · [Database](docs/DATABASE.md) · [Deployment](docs/DEPLOYMENT.md)

<p align="center">
  <img src="docs/screenshots/noryx-cover.webp" alt="Noryx e-commerce operations platform" width="820">
</p>

## At a glance

| Area | Implementation |
| --- | --- |
| Frontend | React, TypeScript, Vite, Tailwind CSS, React Router, Recharts |
| Backend | Node.js, Express, TypeScript, Zod |
| Data | PostgreSQL, Prisma ORM |
| Authentication | bcrypt + JWT in HTTP-only cookies |
| Testing | Vitest + Supertest |
| CI/CD | GitHub Actions |
| Deployment | Render + Neon PostgreSQL |
| API coverage | **282 API tests across 18 files** |

Noryx models the two sides of an e-commerce product in one codebase: a customer-facing shopping experience and the internal operational tools needed to manage it.

> **Portfolio demo:** checkout creates demonstration orders only. No real payment gateway is connected and no payment is collected.

## Product preview

### Customer storefront

<p align="center">
  <img src="docs/screenshots/noryx-storefront.png" alt="Noryx customer storefront" width="820">
</p>

The public experience includes catalogue browsing, product details, search, filters, sorting, account registration, cart, saved addresses, demo checkout and order history.

### Operations platform

The role-protected admin experience supports:

- Operations dashboard
- Product and category management
- Inventory receiving and adjustments
- Inventory movement history and stock thresholds
- Cross-customer order management
- Controlled order status transitions
- Promotion management
- Operational analytics and reporting

The live application contains the working admin routes and workflows; public registration intentionally creates customer accounts only.

## Engineering highlights

- **Full-stack TypeScript architecture** across React and Express
- **PostgreSQL + Prisma** schema, migrations and relational data modelling
- **Controller/service separation** with Zod request validation
- **Serializable checkout transactions** with conditional stock decrements
- **Append-only inventory movement ledger**
- **Server-side promotion recalculation** so the UI is never trusted for discount math
- **Order-line snapshots** preserve product name, SKU and unit price historically
- **HTTP-only cookie authentication** with database-authoritative roles
- **Role-based access control** for customer and administrator workflows
- **Automated API testing and CI/CD**
- **Single production service** serving both the API and built React client

## Customer functionality

- Registration, login and logout
- Catalogue, categories, search, filters, sorting and pagination
- Product detail pages
- Authenticated cart with stock-aware quantity updates
- Saved shipping addresses
- Checkout with optional promotion codes
- Order history and order detail
- Responsive interface

## Admin / operations functionality

- Role-protected admin console
- Operations overview for customers, products, orders and low stock
- Product and category create/update/archive/restore
- Order list, detail and controlled status transitions
- Inventory receiving, adjustments, thresholds and movement history
- Promotion create/edit/enable/disable
- Analytics for order activity, order value, customers, top products and inventory

## Security and reliability

- Password hashing with bcrypt
- JWT stored in an HTTP-only cookie
- SameSite=Lax sessions and Secure cookies in production
- Database role is authoritative; token claims cannot elevate a user
- Helmet security headers
- 100 KB JSON body limit
- Login and registration rate limiting
- CORS restricted to the configured client origin
- Trusted-origin checks on unsafe methods when Origin is present
- Authorization and JWT failure cases covered by automated tests

This is defence-in-depth for a portfolio application, not a claim of complete production security.

## Testing and CI

The API test suite contains **282 tests across 18 files**, covering areas including:

- Authentication and authorization
- Catalogue and categories
- Cart behaviour
- Orders and checkout
- Inventory
- Promotions
- Analytics
- HTTP and authentication security
- Database and application health

GitHub Actions runs with Node.js 20 and PostgreSQL, then applies Prisma migrations, executes the test suite, builds the application and runs frontend lint checks.

## Architecture

```text
Browser
  |
  | React + TypeScript
  | credentialed JSON requests
  v
Express REST API (/api)
  |
  | Prisma ORM
  v
PostgreSQL
```

The client communicates through /api. In development, Vite proxies API requests to Express. In production, one Express process serves both the REST API and the Vite production build.

Sessions use cookies rather than tokens stored in localStorage.

More detail: [Architecture](docs/ARCHITECTURE.md) · [Database](docs/DATABASE.md) · [API](docs/API.md)

## Project structure

```text
client/                 React + Vite storefront and admin UI
server/
  src/                  Routes, controllers, services and middleware
  prisma/               Schema, migrations and seed
  tests/                API tests
docs/                   Architecture, API, database and deployment docs
.github/workflows/      CI
```

## Try the live demo

1. Open **[Noryx](https://commerce-operations-platform.onrender.com)**.
2. Browse the catalogue and try search, filtering and sorting.
3. Register a customer account.
4. Add products to the cart and complete the demo checkout using fictional shipping details.
5. Open order history to inspect the created order.

The admin console requires an authorised administrator account, so public registration cannot grant admin access.

## Local setup

### Prerequisites

- Node.js 20+
- npm 10+
- PostgreSQL 14+

Create a local database:

```sql
CREATE DATABASE commerceops;
```

Install dependencies:

```bash
npm install
```

Create environment files:

```bash
cp client/.env.example client/.env
cp server/.env.example server/.env
```

Example server configuration:

```env
NODE_ENV=development
PORT=3001
CLIENT_ORIGIN=http://localhost:5173
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/commerceops?schema=public"
JWT_SECRET="replace-with-a-long-random-secret-at-least-32-characters"
```

Do not commit real credentials or environment files.

Prepare the database:

```bash
npm run prisma:generate
npm run prisma:migrate
npm run db:seed
```

Run the application:

```bash
npm run dev
```

- Client: http://localhost:5173
- API health: http://localhost:3001/api/health
- Database health: http://localhost:3001/api/health/database

## Useful commands

| Command | Purpose |
| --- | --- |
| npm run dev | Run client and API |
| npm run build | Production build |
| npm test | Run API test suite |
| npm run lint -w client | Frontend lint |
| npm run prisma:generate | Generate Prisma Client |
| npm run prisma:migrate | Apply development migrations |
| npm run prisma:migrate:deploy | Apply production migrations |
| npm run prisma:studio | Open Prisma Studio |
| npm run db:seed | Seed sample catalogue data |

## API overview

All routes are under /api.

| Area | Access |
| --- | --- |
| Health | Public |
| Register / login / logout | Public |
| Catalogue | Public |
| Cart, addresses and orders | Authenticated customer |
| Promotion validation | Authenticated customer |
| Admin operations | ADMIN |

Guest access to admin routes returns 401; authenticated customers without the admin role receive 403.

## Current scope

Deliberately outside the current portfolio scope:

- Real payments
- Email verification and password reset
- MFA or OAuth
- Tax calculation
- Paid shipping
- Gift cards
- Promotion stacking and usage caps
- Suppliers and purchase orders
- Multi-location inventory
- Cost accounting / inventory valuation
- User administration UI

## Deployment

**[Open the live Noryx deployment](https://commerce-operations-platform.onrender.com)**

The production app runs as a Render web service serving both the Express API and React/Vite build, backed by Neon PostgreSQL.

See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for deployment details.

## Author

**Ryan Pathirana**  
Software Engineer · Melbourne, Australia

[GitHub](https://github.com/rpath97) · [LinkedIn](https://linkedin.com/in/ryanpathirana) · [Portfolio](https://rpath97.github.io/ryan-pathirana-portfolio/)

## Licence

Portfolio project for demonstration, technical review and interview discussion.
