# Angular and Spring Boot Full-Stack Product App

Decoupled full-stack product management app pairing a Spring Boot `4.0.0` REST API (`backend-app/`) with an Angular `21` SPA (`angular-app/`).

## Sub-Projects

- [`backend-app/`](./backend-app): Spring Boot `4.0.0` (Java 17) REST API exposing `/api/products` with `@CrossOrigin("*")` and an in-memory H2 database (`jdbc:h2:mem:product-db`). See [`backend-app/README.md`](./backend-app/README.md).
- [`angular-app/`](./angular-app): Angular `21` + Bootstrap 5 client consuming the product API via `ProductService`. See [`angular-app/README.md`](./angular-app/README.md).

## Running Both Tiers

### 1. Start the Backend (`http://localhost:8080`)

```bash
cd backend-app
./mvnw spring-boot:run
```

- Products API: `http://localhost:8080/api/products`
- H2 Console: `http://localhost:8080/h2-console`

### 2. Start the Frontend (`http://localhost:4200`)

```bash
cd angular-app
npm install
ng serve
```
