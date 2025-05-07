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

GitHub Actions kjører tre jobber ved PR til `main`, `dev` eller `40-*`:

```yaml
on:
  pull_request:
    branches:
      - main
      - dev
      - "40-*"
```

### Jobber:

| Jobb        | Beskrivelse                           | Kommando                         |
|-------------|----------------------------------------|----------------------------------|
| `build`     | Kompilerer prosjektet                  | `mvn clean compile`             |
| `test`      | Kjører enhetstester og integrasjonstester | `mvn test`                      |
| `checkstyle`| Kjør Checkstyle med Google-sjekker     | `mvn checkstyle:check`          |

Resultater fra Checkstyle lastes opp som HTML-artifakt.

---

## Testing

### Enhetstester

- Bruker **Mockito** og **JUnit 5**
- Eksempel: `ExtraResidentServiceTest.java`

### Integrasjonstester

- Bruker `@JdbcTest` med import av egne JDBC-repositories
- Bruker `application-test.properties`
- Eksempel: `ExtraResidentServiceIntegrationTest.java`

### Testprofiler

```properties
# application-test.properties
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.flyway.enabled=true
spring.flyway.locations=classpath:db/migration
```

### Kjør tester manuelt

```bash
mvn test
mvn verify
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

- Bruker `google_checks.xml` via `maven-checkstyle-plugin`
- Automatisk kjørt i `verify`-fase og CI
- Rapporter finnes under:
  - `target/site/checkstyle.html` (lokalt)
  - `checkstyle-report` (artifakt i CI)

---

## 🔄 TODO / Mangler

- [ ] Tester for flere controllere og mapper-klasser
- [ ] E2E-profil i bruk (definert som `test-e2e` men ikke aktivert)
- [ ] CI-deploy-jobb ikke definert (antatt at det skjer manuelt eller på ekstern server)
- [ ] Frontend-testing (TODO)
- [ ] Flyway-migreringstest (TODO)
