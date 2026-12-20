# User and Role Many-to-Many JPA Mapping

Spring Boot `3.5.7` (Java 25) lab implementing bidirectional many-to-many user-role associations, UUID-based user identifiers, write-only password serialization, and transactional role assignment.

## Package Layout

Base package: `com.youssef.manytomany`

- `entities/User.java` & `entities/Role.java`: Bidirectional `@ManyToMany` entities with unique username constraints, eager role fetching, and Jackson write-only access for password fields.
- `repositories/UserRepository.java` & `repositories/RoleRepository.java`: Spring Data `JpaRepository` interfaces.
- `service/UserService.java` & `service/UserServiceImpl.java`: `@Transactional` service generating UUIDs, persisting users/roles, and linking roles to users.
- `ManyToManyApplication.java`: Entry point seeding and verifying user-role associations.

## Running the Lab

Configured in [`src/main/resources/application.properties`](./src/main/resources/application.properties) on port `8085` against MySQL/MariaDB (`jdbc:mysql://localhost:3306/User-db?createDatabaseIfNotExist=true`, `ddl-auto=create`).

Ensure MySQL/MariaDB is running locally, verify credentials in [`application.properties`](./src/main/resources/application.properties), and run:

```bash
./mvnw spring-boot:run
```
