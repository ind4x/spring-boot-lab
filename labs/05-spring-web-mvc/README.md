# Spring Web MVC, Thymeleaf, and Role-Based Security

Spring Boot `3.5.7` (Java 25) web application for product management combining server-side Thymeleaf + Bootstrap 5 views, Spring Security session-based RBAC (`USER` read-only vs. `ADMIN` full CRUD), Bean Validation, and an in-memory H2 database.

## Screens

| Login | Product Catalog |
| :--- | :--- |
| ![Login](./screenshots/login.png) | ![Products](./screenshots/products.png) |

| Create Product | Update Product |
| :--- | :--- |
| ![New Product](./screenshots/new.png) | ![Update Product](./screenshots/update.png) |

## Code Organization

Base package: `com.youssef.springweb`

- `entities/Product.java`: JPA entity with Bean Validation constraints (`@NotEmpty`, `@Size`, `@Min`).
- `reposetories/ProductRepository.java`: Spring Data JPA repository.
- `service/ProductService.java` & `ProductServiceImpl.java`: Business logic layer.
- `security/SecurityConfig.java`: `HttpSecurity` rules enforcing `USER` and `ADMIN` roles.
- `web/ProductController.java` & `web/ProductRestAPI.java`: Thymeleaf MVC controller and REST endpoints.
- `src/main/resources/templates/`: Thymeleaf HTML views and layout fragments.

## Running Locally

Configured in [`src/main/resources/application.properties`](./src/main/resources/application.properties) with H2 in-memory storage (`jdbc:h2:mem:product-db`, user `sa`, password `password`) on port `8080`:

```bash
./mvnw spring-boot:run
```

- Application: `http://localhost:8080`
- H2 console: `http://localhost:8080/h2-console`
