# Installasjon

Denne siden forklarer hvordan man setter opp og kjører prosjektet lokalt.

## Backend

### Forutsetninger

Følgende må være installert på maskinen:
- Java 21
- Maven 3.8+
- MySQL 8+ (ekstern database benyttes i praksis)

### Konfigurasjon

Opprett en `.env`-fil i rotmappen med følgende innhold:

```env
DATABASE_URL=
DATABASE_USER=
DATABASE_PASSWORD=
SPRING_DATABASE_DRIVER=

GMAIL_HOST=
GMAIL_PORT=
GMAIL_USER=
GMAIL_PASSWORD=
```

### Bygging og kjøring

Kjør følgende kommandoer for å bygge og starte backend-applikasjonen:

```bash
mvn clean install
mvn spring-boot:run
```

Backend kjører som standard på `http://localhost:8080`.

## Frontend

### Forutsetninger

Følgende må være installert på maskinen:
- Node.js 18+
- npm 9+

### Konfigurasjon

Opprett en `.env`-fil i rotmappen med følgende innhold:

```env
NEXTAUTH_URL=
NEXTAUTH_SECRET=
```

### Bygging og kjøring

Kjør følgende kommandoer for å bygge og starte backend-applikasjonen:

```bash
npm install
npm run build
```

Frontend kjører som standard på `http://localhost:3000`.