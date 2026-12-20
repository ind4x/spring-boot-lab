# spring-boot-lab

Course work for the Spring Boot and Java Enterprise module at Mundiapolis University: six Maven-based labs that go from Inversion of Control to a decoupled Angular and Spring Boot application, plus a digital banking capstone with OAuth2/JWT security.

## Curriculum path

| Stage | Module | Core Methodology | Primary Deliverables | Reference |
| :--- | :--- | :--- | :--- | :--- |
| **01. Fundamentals** | **[01-java-ioc-di](./labs/01-java-ioc-di)** | Inversion of Control (IoC), Dependency Injection (DI), XML and annotation-based wiring | Loose coupling architecture | [Lab](./labs/01-java-ioc-di/README.md) |
| **02. Persistence** | **[02-spring-data-jpa](./labs/02-spring-data-jpa)** | Spring Data JPA, Hibernate ORM, repositories, auto-DDL schema generation | Entity relational mapping | [Lab](./labs/02-spring-data-jpa/README.md) |
| **03. Persistence** | **[03-spring-jpa-hospital-management](./labs/03-spring-jpa-hospital-management)** | Clinical data modeling, bidirectional JPA relationships, transactional service layer | Healthcare management backend | [Lab](./labs/03-spring-jpa-hospital-management/README.md) |
| **04. Security** | **[04-spring-security-auth](./labs/04-spring-security-auth)** | Spring Security, user-role many-to-many mapping, PasswordEncoder, authentication service | Identity and role management tier | [Lab](./labs/04-spring-security-auth/README.md) |
| **05. Web MVC** | **[05-spring-web-mvc](./labs/05-spring-web-mvc)** | Server-side MVC architecture, Thymeleaf templates, session security, form validation | Product lifecycle management app | [Lab](./labs/05-spring-web-mvc/README.md) |
| **06. Full-Stack** | **[06-angular-spring-fullstack](./labs/06-angular-spring-fullstack)** | Decoupled Spring Boot 3 REST API and Angular SPA, HttpClient, CORS | Product catalog management | [Lab](./labs/06-angular-spring-fullstack/README.md) |
| **Project** | **[digital-banking-system](./projects/digital-banking-system)** | Enterprise banking platform, OAuth2/JWT security, financial ledgers, Angular UI | Full-stack digital bank | [Project](./projects/digital-banking-system/README.md) |

## Directory map

```text
labs/01-java-ioc-di/                      reflection, XML and annotation wiring (org.yss.*)
labs/02-spring-data-jpa/                  Product entity, repository, REST service
labs/03-spring-jpa-hospital-management/
labs/04-spring-security-auth/
labs/05-spring-web-mvc/
labs/06-angular-spring-fullstack/
projects/digital-banking-system/          backend + frontend
```

## Build and run

Requires JDK 17+ (some modules declare a newer Java version in their `pom.xml`), Maven 3.8+ or the bundled `./mvnw`, and Node.js 20+ for the Angular modules. Persistence uses in-memory H2 or MySQL 8.0 depending on the module.

```bash
git clone git@github.com:ind4x/spring-boot-lab.git
cd spring-boot-lab/labs/02-spring-data-jpa
./mvnw spring-boot:run
```

When the H2 console is enabled in a module's `application.properties`, it is served at `http://localhost:8080/h2-console`.

Full-stack modules, for example the banking capstone:

```bash
cd projects/digital-banking-system/backend
./mvnw spring-boot:run

cd projects/digital-banking-system/frontend
npm install
npm start
```

The frontend opens at `http://localhost:4200`.

## Frameworks used

Spring Boot 3.x, Spring Data JPA, Hibernate, Spring Security, Spring OAuth2 Resource Server, Thymeleaf, Angular 21, TypeScript, Bootstrap 5, H2, MySQL, Maven, npm.

## License

MIT. See [LICENSE](LICENSE). Modules 01 to 03 also ship their own copy.

## Author

Youssef Fellah - https://github.com/ind4x

## Collaborators

None. This is a solo repository. Issues and pull requests are welcome.
