# CI og Testing

Denne siden dokumenterer hvordan kontinuerlig integrasjon (CI), testing og kodekvalitet er satt opp i backend-prosjektet.

## Oppsummert

- **CI-verktøy**: GitHub Actions
- **Testing**: JUnit 5 + Mockito + Spring Boot (`@JdbcTest`)
- **Dekning**: JaCoCo (`mvn verify`)
- **Kodekvalitet**: Google Checkstyle
- **Bygg og kjør**:
  ```bash
  mvn clean install
  mvn spring-boot:run
  ```

---

## CI-workflow (`.github/workflows/build.yml`)

GitHub Actions kjører tre jobber ved PR til `main` eller `dev`:

```yaml
on:
  pull_request:
    branches:
      - main
      - dev
```

### Jobber:

| Jobb        | Beskrivelse                           | Kommando                         |
|-------------|----------------------------------------|----------------------------------|
| `build`     | Kompilerer prosjektet                  | `mvn clean compile`             |
| `test`      | Kjører enhetstester og integrasjonstester | `mvn test`                      |
| `checkstyle`| Kjør Checkstyle med Google-sjekker     | `mvn checkstyle:check`          |

---

## Testing

### Enhetstester

- Bruker `Mockito` og `JUnit 5`
- Eksempel: `ExtraResidentServiceTest.java`

### Integrasjonstester

- Bruker `@JdbcTest` med import av egne JDBC-repositories
- Bruker `application-test.properties`
- Eksempel: `ExtraResidentServiceIntegrationTest.java`

### Ende til Ende (E2E) tester
- Bruker `Cypress`
- Bruker `application-test.properties` med H2-database
- Eksempel: `register.cy.ts`

### Testprofiler

```properties
# application-test.properties
spring.datasource.url=jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1;MODE=MySQL
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.sql.init.mode=always

spring.flyway.enabled=true
spring.flyway.locations=classpath:db/migration
spring.flyway.baseline-on-migrate=true
flyway.url=jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1
flyway.user=sa
flyway.password=

spring.flyway.placeholders.alter_column=ALTER COLUMN
spring.flyway.placeholders.rename_column_start=RENAME COLUMN
spring.flyway.placeholders.rename_column_end=
```

```properties
# application-test-e2e.properties
spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.mail.MailSenderAutoConfiguration
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.datasource.url=jdbc:h2:mem:testdb;MODE=MySQL;
spring.mail.username=dummy
spring.flyway.default-schema=PUBLIC
```

### Kjør tester manuelt

- Enhetester og integrasjonstester kan kjøres lokalt med Maven:
```bash
mvn test
```
- For å kjøre E2E-tester, må du først starte backend-serveren:
```bash
mvn spring-boot:run -Ptest-e2e
```
- Deretter kan du kjøre Cypress-testene:
```bash
npx cypress open
```
- For å kjøre testene i headless-modus (uten GUI):
```bash
npx cypress run
```

---

##  Testdekning (JaCoCo)

- Dekning genereres ved:
  ```bash
  mvn verify
  ```
- Rapporter i: `target/site/jacoco/index.html`
- Følgende pakker er ekskludert:
  ```xml
  <exclude>**/model/**</exclude>
  <exclude>**/config/**</exclude>
  ```
---

##  Kodekvalitet (Checkstyle)

- Bruker `google_checks.xml` via `maven-checkstyle-plugin` hos VSCode
- Automatisk kjørt i `verify`-fase og CI
- 
---

## TODO / Mangler

- [ ] Tester for flere controllere og mapper-klasser
- [ ] CI-deploy-jobb ikke definert (antatt at det skjer manuelt eller på ekstern server)
- [ ] Frontend-testing (TODO)
- [ ] Flyway-migreringstest (TODO)
