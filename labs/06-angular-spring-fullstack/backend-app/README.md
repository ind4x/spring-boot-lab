# Product Management Spring Boot REST API

Spring Boot `4.0.0` (Java 17) backend exposing product CRUD operations for the Angular client, backed by an in-memory H2 database.

## Code Layout

Base package: `com.youssef.backendapp`

- `entities/Product.java`: JPA entity (`id`, `name` with `@NotEmpty`, `price` with `@Min(0)`, `selected`).
- `repositories/ProductRepository.java`: Spring Data `JpaRepository`.
- `services/ProductService.java` & `ProductServiceImpl.java`: Service abstraction over the repository.
- `web/ProductRestAPI.java`: `@RestController` mapped to `/api` with `@CrossOrigin("*")` (`GET /api/products`, `DELETE /api/products/{id}`).
- `BackendAppApplication.java`: Application entry point with a `CommandLineRunner` seeding initial H2 rows.

## Configuration and Startup

Configured in [`src/main/resources/application.properties`](./src/main/resources/application.properties) on port `8080` using H2 (`jdbc:h2:mem:product-db`, user `sa`, password `password`, `ddl-auto=create`):

```bash
./mvnw spring-boot:run
```

- API base URL: `http://localhost:8080/api/products`
- H2 console: `http://localhost:8080/h2-console`
