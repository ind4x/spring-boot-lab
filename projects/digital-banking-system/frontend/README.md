# Digital Banking Frontend

Angular `21` (TypeScript `5.9`) single-page client for the Digital Banking platform, built with standalone components, Reactive Forms, Bootstrap `5.3`, Bootstrap Icons, and Chart.js `4.5`.

## Application Structure (`src/app/`)

- `login/`: JWT login screen.
- `home/` & `admin-dashboard/`: Landing view and admin KPI dashboard with Chart.js account distribution charts.
- `customers/`, `new-customer/`, `edit-customer/`: Customer listing, search, creation, and editing.
- `accounts/`, `new-current-account/`, `new-saving-account/`: Account overview and creation flows for current (overdraft) and savings (interest rate) accounts.
- `operations/`, `new-operation/`: Paginated transaction history and debit/credit/transfer forms.
- `navbar/`: Role-aware navigation bar adapting to decoded JWT authorities.
- `services/`: `AuthService`, `CustomerService`, `AccountService`.
- `guards/` & `interceptor/`: `auth-guard.ts` for protected routes and `app-http-interceptor.ts` for attaching JWT bearer headers.
- `model/`: TypeScript DTO interfaces (`customer.ts`, `account.ts`, `operation.ts`, `transfer-request.ts`).

## Development and Testing

Ensure the Spring Boot backend is running on `http://localhost:8085`, then install dependencies and start the dev server:

```bash
npm install
ng serve
```

- App URL: `http://localhost:4200/`
- Unit tests (Vitest): `ng test`
- Production build: `ng build`
