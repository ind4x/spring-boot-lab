# Digital Banking Backend

Spring Boot `3.4.1` (Java 17) REST API for the Digital Banking platform, featuring stateless JWT/OAuth2 Resource Server security, MySQL persistence via Spring Data JPA, transactional banking operations, and a Telegram bot powered by OpenAI.

## Architecture and Packages

Base package: `com.youssef.backend`

- `entities/`: `Customer`, `BankAccount` (single-table inheritance with `CurrentAccount` and `SavingAccount`), `AccountOperation`, `AppUser`, `AppRole`.
- `enums/`: `AccountStatus`, `OperationType`.
- `repositories/`: Spring Data repositories for customers, accounts, operations, users, and roles.
- `dtos/` & `mappers/`: Isolated DTOs (`CustomerDTO`, `BankAccountDTO`, `CurrentAccountDTO`, `SavingAccountDTO`, `AccountOperationDTO`, `DebitCreditDTO`, `TransferRequestDTO`) and `BankAccountMapper`.
- `services/`: `@Transactional` business services (`CustomerService`, `BankAccountService`, `AccountOperationService`, `AccountService`, `OpenAiService`).
- `exeptions/`: Custom domain exceptions (`BalanceNotSufficientException`, `BankAccountNotFoundException`, `CustomerNotFoundException`).
- `security/`: `SecurityConfig` configuring stateless OAuth2 Resource Server JWT validation and RBAC.
- `web/`: REST controllers (`SecurityRestController`, `CustomerRestController`, `BankAccountRestController`, `AccountOperationRestController`).
- `bot/` & `config/`: `TelegramBotService` and `BotConfig` handling Telegram commands (e.g., `/vir [Source] [Dest] [Amount]`) and OpenAI `gpt-3.5-turbo` responses.

## REST API Overview

### Auth

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/auth/login` | Authenticate user and issue JWT |
| `GET` | `/auth/profile` | Return authenticated user profile |

### Customers

| Method | Endpoint | Role | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/customers` | `USER` | List all customers |
| `GET` | `/customers/search` | `USER` | Search customers by keyword |
| `POST` | `/customers` | `ADMIN` | Create a customer |
| `DELETE` | `/customers/{id}` | `ADMIN` | Delete a customer |

### Accounts and Operations

| Method | Endpoint | Role | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/accounts/{id}` | `USER` | Retrieve account details |
| `GET` | `/accounts/{id}/operations` | `USER` | List account operations |
| `POST` | `/accounts/debit` | `ADMIN` | Debit an account |
| `POST` | `/accounts/credit` | `ADMIN` | Credit an account |
| `POST` | `/accounts/transfer` | `USER` | Transfer between accounts |

## Configuration and Startup

Requires Java 17, Maven, and MySQL. Edit [`src/main/resources/application.properties`](./src/main/resources/application.properties) as needed (defaults: port `8085`, `jdbc:mysql://localhost:3306/BANK?createDatabaseIfNotExist=true`, `ddl-auto=create`). Export `OPENAI_API_KEY` and `TELEGRAM_BOT_TOKEN` if running the Telegram assistant.

```bash
./mvnw spring-boot:run
```

The API listens on `http://localhost:8085` and seeds sample data on startup.
