# Spring Data JPA and Product REST Service

Spring Boot `3.5.6` (Java 17) lab covering JPA entity mapping, Spring Data derived queries and custom JPQL (`@Query`), Hibernate DDL management, and JSON exposition over Spring Web.

## Package Layout

Base package: `ma.youssef.orm_jpa_hibernate_springdata`

- `Entities/Product.java`: JPA `@Entity` with `GenerationType.IDENTITY` primary key and Lombok annotations.
- `Repository/ProductRepository.java`: `JpaRepository` interface with derived query methods (e.g., `findByNameContains`) and custom JPQL queries using `@Param`.
- `Web/ProductRestService.java`: `@RestController` exposing product queries as JSON.
- `OrmJpaHibernateSpringDataApplication.java`: Application entry point.

## Configuration and Startup

Configured in [`src/main/resources/application.properties`](./src/main/resources/application.properties):

- **Port:** `8085`
- **Database:** MySQL/MariaDB at `jdbc:mysql://localhost:3306/products-db?createDatabaseIfNotExist=true` (`ddl-auto=create`). Commented-out H2 in-memory settings (`jdbc:h2:mem:product-db`) are included in the same file for local prototyping without MySQL.

Run with Maven or the included wrapper:

```bash
./mvnw spring-boot:run
```
