# Installasjon

Denne siden forklarer hvordan man setter opp og kjører backend-prosjektet lokalt. Frontend og Flyway-delen er foreløpig merket som TODO.

## Backend

### Forutsetninger

Følgende må være installert på maskinen:
- Java 21
- Maven 3.8+
- MySQL 8+ (ekstern database benyttes i praksis)
- Git


### Konfigurasjon

Opprett en `.env`-fil i rotmappen med følgende innhold:

```env
 -todo
```

### Bygging og kjøring

Kjør følgende kommandoer for å bygge og starte backend-applikasjonen:

```bash
mvn clean install
mvn spring-boot:run
```

Backend kjører som standard på `http://localhost:8080`.

### Swagger

Swagger UI er aktivert lokalt og tilgjengelig på:  
`http://localhost:8080/swagger-ui/index.html`

## Frontend

**TODO:** Legg til installasjons- og oppstartsinstruksjoner for frontend når dette er klart.

## Flyway

**TODO:** Flyway migrasjoner er aktivert, men mer dokumentasjon vil bli lagt til her.