<div align="center">

# LunaFit

**Full-stack women's fitness fashion e-commerce**

[Português](README.md) | [English](README.en.md) | [Online store](https://lunafit-azure.vercel.app)

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?logo=typescript)
![Prisma](https://img.shields.io/badge/Prisma-6.19-2D3748?logo=prisma)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-4169E1?logo=postgresql)

</div>

## Overview

LunaFit is an e-commerce application for women's fitness clothing, with a public catalog, promotions, customer accounts, shopping cart, orders, notifications and an administrative dashboard. The project documentation identifies Vercel as its production hosting environment.

## Features

- Product catalog, publication controls, inventory and scheduled promotions.
- Google OAuth and email/password accounts, email confirmation and password recovery.
- Authenticated cart and checkout, order tracking and customer notifications.
- Mercado Pago Payment Brick for Pix, cards and boleto, payment updates and administrative refunds.
- Melhor Envio shipping quotes, tracking and shipping status updates.
- Administrative analytics and product image storage.

## Technology stack

| Area | Technology |
| --- | --- |
| Application | Next.js 16 App Router, React 19, TypeScript 5.6 |
| Styling | Tailwind CSS 3.4 |
| Persistence | Prisma 6.19, PostgreSQL (Neon) |
| Authentication | Auth.js 5 beta, Google OAuth |
| Payments | Mercado Pago SDK / Payment Brick |
| Shipping | Melhor Envio |
| Email | Resend |
| Images and hosting | Vercel Blob, Vercel |
| Quality tools | ESLint, TypeScript |

## Architecture

```mermaid
flowchart LR
    C[Customer] --> N[Next.js App Router]
    A[Administrator] --> N
    N --> F[Features and Route Handlers]
    F --> P[Prisma]
    P --> D[(PostgreSQL Neon)]
    F --> G[Auth.js / Google]
    F --> B[Vercel Blob]
    F --> E[Resend]
    F --> M[Mercado Pago]
    F --> S[Melhor Envio]
    M -->|Webhook| F
    S -->|Webhook| F
```

This is a logical architecture view, not an audited deployment topology. The application organizes functionality into feature modules, public storefront routes and protected administration routes.

## Domain model

```mermaid
erDiagram
    User ||--o{ CartItem : owns
    Product ||--o{ CartItem : references
    User ||--o{ Order : places
    Order ||--o{ OrderItem : contains
    Product o|--o{ OrderItem : references
    Order ||--o{ OrderStatusEvent : records
    User ||--o{ CustomerNotification : receives
    Order o|--o{ CustomerNotification : generates
```

The Prisma schema stores monetary values as integer cents, preserves historical product information in order items, and separates payment and shipping status fields.

## Project structure

| Path | Responsibility |
| --- | --- |
| src/app/(store) | Public storefront |
| src/app/admin/(protected) | Protected administrative pages |
| src/app/api | Route handlers |
| src/features/auth | Customer authentication |
| src/features/cart, src/features/orders | Cart and order flows |
| src/features/products | Product rules, validation and components |
| src/features/analytics | Analytics events and indicators |
| src/features/admin | Administration |
| src/lib | Shared infrastructure |
| src/config | Environment-based store configuration |
| prisma/migrations | PostgreSQL migrations |
| prisma/migrations-sqlite | Archived SQLite migration history |

## Selected HTTP endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | /api/products?active=true | List active products |
| GET | /api/products | Administrative listing |
| POST | /api/products | Authorized product creation |
| GET / POST | /api/auth/[...nextauth] | Authentication handlers |
| POST | /api/webhooks/mercadopago | Payment events |
| POST | /api/webhooks/melhor-envio | Shipping events |

## Local development

Use a compatible Node.js version supporting the environment-file flags in package scripts, npm, an isolated PostgreSQL database and sandbox integration credentials. Never use the production database for development.

1. Install dependencies with `npm install`.
2. Copy `.env.example` to `.env.local` and configure your development credentials.
3. Set `AUTH_URL` and `NEXT_PUBLIC_APP_URL` to `http://127.0.0.1:3210` for local development.
4. Generate Prisma and apply migrations to the isolated database:

```bash
npm run db:generate
npm run db:init
npm run dev
```

Storefront: http://127.0.0.1:3210

Administration: http://127.0.0.1:3210/admin

See the [Portuguese setup guide](README.md#setup-local) for the complete environment variable reference and provider configuration.

## External integrations

- **Google OAuth:** configure a web application callback at `http://127.0.0.1:3210/api/auth/callback/google` for local development.
- **Resend:** configure the API key and sender. Use a verified domain for real customers; test senders may have recipient restrictions.
- **Mercado Pago:** use test credentials and supported test payment data. Payment events are processed through the webhook route. The handler invokes signature validation and retrieves payment details from the provider.
- **Melhor Envio:** use sandbox credentials and the sandbox base URL. Product packaging dimensions and weight affect quotes. The shipping webhook verifies an HMAC signature and updates order information transactionally.
- **Vercel:** production environment variables and Neon/Blob integrations are described in the Portuguese guide. Do not copy production secrets into local files or documentation.

## Demo catalog

Only on an isolated development database:

```bash
npm run db:seed:demo
npm run db:clear:demo
```

The first command creates six fictional products; the second removes demo products, according to the original documentation. Never run these commands against the live store.

## Quality checks

```bash
npm run typecheck
npm run lint
npm run build
npm run db:verify
```

Run database-related checks only against an isolated development database. These scripts were identified in package.json but were not executed during this documentation review. No automated test script was identified in that manifest.

## Security and limitations

Static inspection identified administrative layout protection, access checks and input validation in the products API, and webhook signature validation mechanisms. These observations do not establish security certification, payment compliance or production readiness.

Environment files are excluded by Git ignore rules, except the example template. Never commit credentials, payment data or customer information.

Suggested next steps: isolated CI for lint, type checking and build; sandbox checkout and webhook tests; security and privacy review; real screenshots using fictional data. Production availability and behavior were not tested during this review.

## Author

[Wastênio da Silva Rocha](https://github.com/wastenio) · [LinkedIn](https://www.linkedin.com/in/wastenio-da-silva-rocha)
