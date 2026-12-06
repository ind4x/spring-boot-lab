# Spring Boot & Enterprise Java Lab

This repository hosts practical implementations, software architecture patterns,
and full-stack enterprise systems developed for the Spring Boot and Java
Enterprise curriculum at Mundiapolis University.

---

## Laboratory & Project Overview

The curriculum progresses from core Inversion of Control principles through
Spring Data JPA persistence, security, server-side MVC, and decoupled
full-stack Angular and Spring Boot applications.

| Stage | Module | Core Methodology | Primary Deliverables | Reference |
| :--- | :--- | :--- | :--- | :--- |
| **01. Fundamentals** | **[01-java-ioc-di](./labs/01-java-ioc-di)** | Inversion of Control (IoC), Dependency Injection (DI), XML and annotation-based wiring | Loose coupling architecture | [Lab](./labs/01-java-ioc-di/README.md) |
| **02. Persistence** | **[02-spring-data-jpa](./labs/02-spring-data-jpa)** | Spring Data JPA, Hibernate ORM, repositories, auto-DDL schema generation | Entity relational mapping | [Lab](./labs/02-spring-data-jpa/README.md) |
| **03. Persistence** | **[03-spring-jpa-hospital-management](./labs/03-spring-jpa-hospital-management)** | Clinical data modeling, bidirectional JPA relationships, transactional service layer | Healthcare management backend | [Lab](./labs/03-spring-jpa-hospital-management/README.md) |
| **04. Security** | **[04-spring-security-auth](./labs/04-spring-security-auth)** | Spring Security, user-role many-to-many mapping, PasswordEncoder, authentication service | Identity and role management tier | [Lab](./labs/04-spring-security-auth/README.md) |
| **05. Web MVC** | **[05-spring-web-mvc](./labs/05-spring-web-mvc)** | Server-side MVC architecture, Thymeleaf templates, session security, form validation | Product lifecycle management app | [Lab](./labs/05-spring-web-mvc/README.md) |
| **06. Full-Stack** | **[06-angular-spring-fullstack](./labs/06-angular-spring-fullstack)** | Decoupled Spring Boot 3 REST API and Angular SPA, HttpClient, CORS | Product catalog management | [Lab](./labs/06-angular-spring-fullstack/README.md) |
| **Project** | **[digital-banking-system](./projects/digital-banking-system)** | Enterprise banking platform, OAuth2/JWT security, financial ledgers, Angular UI | Full-stack digital bank | [Project](./projects/digital-banking-system/README.md) |

---

## Repository Structure

All standalone laboratory exercises are organized sequentially under `labs/`,
while the capstone full-stack application resides under `projects/`.

```text
spring-boot-lab/
├── labs/
│   ├── 01-java-ioc-di/                      # Core IoC/DI patterns with reflection and Spring
│   ├── 02-spring-data-jpa/                  # Spring Data JPA, Hibernate ORM, and JPQL queries
│   ├── 03-spring-jpa-hospital-management/   # Relational healthcare domain model and REST layer
│   ├── 04-spring-security-auth/             # User-role authentication and RBAC persistence
│   ├── 05-spring-web-mvc/                   # Thymeleaf MVC with Spring Security and JPA
│   └── 06-angular-spring-fullstack/         # Decoupled Angular frontend and Spring Boot REST API
├── projects/
│   └── digital-banking-system/              # Full-stack digital banking platform (backend + frontend)
├── .gitignore
├── LICENSE
└── README.md
```

---

## General Running Instructions

Each module is self-contained with its own Maven configuration and, for
full-stack modules, a separate Angular frontend workspace.

### Prerequisites

- **Java Development Kit:** JDK 17 or higher (JDK 25 for modules configured with Java 25 in `pom.xml`)
- **Build Tool:** Apache Maven 3.8+ or the bundled Maven wrapper (`./mvnw`)
- **Node.js & npm:** Node.js 20+ (for full-stack Angular modules)
- **Database:** In-memory H2 or MySQL 8.0

### Setup and Environment

1. **Clone the repository:**
   ```bash
   git clone git@github.com:ind4x/spring-boot-lab.git
   cd spring-boot-lab
   ```

### Executing Backend Modules

Navigate into a Spring Boot lab directory and launch the application with the
bundled Maven wrapper:

```bash
cd labs/02-spring-data-jpa
./mvnw spring-boot:run
```

Access the H2 database console (when enabled in `application.properties`) at
`http://localhost:8080/h2-console`.

### Executing Full-Stack Modules

For modules with an Angular frontend, for example
`projects/digital-banking-system`:

1. **Launch the Spring Boot backend:**
   ```bash
   cd projects/digital-banking-system/backend
   ./mvnw spring-boot:run
   ```
2. **Launch the Angular frontend:**
   ```bash
   cd projects/digital-banking-system/frontend
   npm install
   npm start
   ```
   Open `http://localhost:4200` in your web browser.

---

## Technology Stack

The repository combines Java enterprise backend frameworks with modern frontend
tooling and relational persistence.

- **Backend:** Java 17+, Spring Boot 3.x, Spring Data JPA, Spring Security, Spring OAuth2 Resource Server, Hibernate, Thymeleaf
- **Frontend:** Angular 21, TypeScript, HTML5/CSS3, Bootstrap 5
- **Persistence & Databases:** H2 In-Memory Database, MySQL
- **Build & Dependency Management:** Apache Maven (`pom.xml`), npm (`package.json`)

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Author

- **Author:** Youssef Fellah ([ind4x_](https://github.com/ind4x))
- **Institution:** Mundiapolis University, Engineering Cycle
