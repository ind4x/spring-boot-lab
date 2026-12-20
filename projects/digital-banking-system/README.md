# Digital Banking System

Full-stack banking platform built with a Spring Boot `3.4.1` JWT/OAuth2 REST API (plus a Telegram/OpenAI assistant) and an Angular `21` SPA with Chart.js dashboards.

## Components

- [`backend/`](./backend): Spring Boot `3.4.1` (Java 17) API running on port `8085` with MySQL (`BANK`), Spring Security OAuth2 Resource Server (JWT), single-table account inheritance (`CurrentAccount` / `SavingAccount`), transactional operations, and Telegram + OpenAI integration. See [`backend/README.md`](./backend/README.md).
- [`frontend/`](./frontend): Angular `21` (TypeScript `5.9`, Bootstrap `5.3`, Chart.js `4.5`) client running on port `4200` with JWT bearer interceptor, route guards, KPI dashboard, and CRUD workflows. See [`frontend/README.md`](./frontend/README.md).
- [`screenshots/`](./screenshots): UI captures covering login, home dashboard, customer management, account creation, and transfers.

## Core Capabilities

- **Stateless Auth and RBAC:** JWT authentication with `USER` and `ADMIN` roles enforced on both backend endpoints and Angular route guards.
- **Customer & Account Management:** Customer CRUD and search; current accounts (overdraft limit) and savings accounts (interest rate) linked to customer profiles.
- **Banking Operations:** Transactional debits, credits, account-to-account transfers, and paginated operation histories.
- **AI Telegram Assistant:** Natural-language inquiries and transfer commands via `YssBankBot` backed by OpenAI `gpt-3.5-turbo`.

## Running Locally

### 1. Backend (`http://localhost:8085`)

Requires Java 17, Maven, and MySQL. Review [`backend/src/main/resources/application.properties`](./backend/src/main/resources/application.properties) (defaults to `jdbc:mysql://localhost:3306/BANK?createDatabaseIfNotExist=true`) and set `OPENAI_API_KEY` and `TELEGRAM_BOT_TOKEN` in your environment if using the bot:

```bash
cd backend
./mvnw spring-boot:run
```

### 2. Frontend (`http://localhost:4200`)

Requires Node.js and `npm`:

```bash
cd frontend
npm install
ng serve
```
