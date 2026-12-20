# Java IoC and Dependency Injection

Hands-on Java project comparing four coupling and wiring approaches across a `dao` / `metier` / `pres` layered architecture: static instantiation, reflection-based dynamic loading, Spring XML wiring, and Spring annotation-based DI.

## Modules

- `src/main/java/org/yss/dao/`: `IDao` contract and primary `DaoImpl`.
- `src/main/java/org/yss/ext/`: Alternative `DaoImpl2` implementation.
- `src/main/java/org/yss/metier/`: `IMetier` contract and `MetierImpl` business logic.
- `src/main/java/org/yss/pres/`: Entry points for each wiring strategy:
  - `PresDepForte`: Tight coupling via `new`.
  - `PresDepFaibleClassique`: Reflection-based instantiation reading [`src/main/resources/config.txt`](./src/main/resources/config.txt).
  - `PresSpringXml`: Spring IoC container configured via [`src/main/resources/config.xml`](./src/main/resources/config.xml).
  - `PresSpringAnnotation`: Annotation-driven Spring wiring (`@Component`, `@Autowired`, [`src/main/resources/application.properties`](./src/main/resources/application.properties)).

## Running the Entry Points

Requires Java and Maven (`pom.xml`):

```bash
# Reflection-based loose coupling
mvn compile exec:java -Dexec.mainClass="org.yss.pres.PresDepFaibleClassique"

# Spring XML context
mvn compile exec:java -Dexec.mainClass="org.yss.pres.PresSpringXml"

# Spring annotation context
mvn compile exec:java -Dexec.mainClass="org.yss.pres.PresSpringAnnotation"
```
