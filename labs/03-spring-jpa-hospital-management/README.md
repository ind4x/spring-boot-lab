# Hospital Management JPA Modeling

Spring Boot `3.5.6` (Java 17) persistence lab modeling clinical relationships (`Patient`, `Doctor`, `RendezVous`, `Consultation`) with bidirectional JPA mappings and transactional service methods.

## Domain Model

Base package: `ma.youssef.exemplepatient`

- **Entities (`entities/`):**
  - `Patient`: One-to-many with `RendezVous`.
  - `Doctor`: One-to-many with `RendezVous`.
  - `RendezVous`: Many-to-one with `Patient` and `Doctor`; one-to-one with `Consultation`.
  - `Consultation`: Clinical record linked to a `RendezVous`.
- **Repositories (`repositories/`):** `PatientRepository`, `DoctorRepository`, `RendezVousRepository`, `ConsultationRepository`.
- **Services (`service/`):** `HospitalService`, `HospitalServiceImpl`, and `PatientInterface` encapsulating `@Transactional` workflows.
- **Entry Point:** `ExemplePatientApplication.java`.

## Running the Lab

Configured in [`src/main/resources/application.properties`](./src/main/resources/application.properties) on port `8085` with MySQL/MariaDB (`jdbc:mysql://localhost:3306/medecin-db?createDatabaseIfNotExist=true`, `ddl-auto=create`).

Ensure MySQL/MariaDB is running locally, adjust credentials in [`application.properties`](./src/main/resources/application.properties) if needed, and launch:

```bash
./mvnw spring-boot:run
```
