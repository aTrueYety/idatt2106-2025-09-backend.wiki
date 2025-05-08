# System Sikkerhet

Denne siden beskriver sikkerhetsarkitekturen og praksisene som er brukt i systemet. Applikasjonen benytter moderne autentisering med JWT, autorisering basert på roller, inputvalidering, sikker e-posthåndtering og beskyttelse mot vanlige sikkerhetstrusler.

---

## Autentisering og Autentiseringsflyt

Autentisering implementeres via Spring Security med `BCryptPasswordEncoder` og JWT-token.

### Register & Login
- Brukere kan registrere seg med gyldig e-post, unikt brukernavn og sterkt passord.
- Login validerer passord og returnerer JWT-token med følgende claims:
  - `username`
  - `userId`
  - `isAdmin`
  - `isSuperAdmin`

### Token-generering og validering
Token signeres med HMAC SHA-256 via `JwtService`. Tokenverifisering skjer i `JwtAuthenticationFilter` og WebSocket-interceptor.

---

## Autentisering over WebSocket

WebSocket-endepunktet `/ws` støtter JWT-beskyttet tilkobling:

- Token sendes som URL-parameter (`token=...`)
- `WebSocketAuthHandshakeInterceptor` validerer token og legger bruker-ID i konteksten.
- Tilgang kontrolleres på server via STOMP-topic-ruting.

---

## Autorisasjon og Roller

Brukere kan ha følgende roller:
- **Vanlig bruker** (`ROLE_USER`)
- **Admin** (`ROLE_ADMIN`)
- **Superadmin** (`ROLE_SUPER_ADMIN`)

Brukere kan oppgraderes til admin via e-postinvitasjon og registreringsnøkkel.

---

## Passord og Kontoendringer

- Passord må være minst 8 tegn, og inneholde både bokstaver og tall.
- Endring av passord krever gyldig nåværende passord.
- Brukere kan ikke endre til et brukernavn som allerede eksisterer.
- E-postendringer re-initialiserer e-postbekreftelse.

---

## E-post og Tilbakestilling av Passord

Systemet bruker Gmail SMTP for utsending av:
- Velkomstmail
- Admin-invitasjon
- Passord-reset

Reset-lenken inneholder en UUID-basert nøkkel, lagret midlertidig i `password_reset_key`-tabellen. E-post sendes med `EmailService` og HTML-maler fra `EmailTemplates`.

---

## Inputvalidering

Alle eksterne forespørsler valideres eksplisitt via `Validate`-verktøysklasse: 
- Ikke-null
- Ikke-tom streng
- Regex-sjekk for e-post
- Brukertilgang kontrolleres eksplisitt i sensitive endepunkter

---

## CORS

`CorsConfig` begrenser forespørsler til tillatte domener via:
- `spring.cors.allowed-origins` (`http://localhost:3000`, `http://localhost:4000` i utvikling)
- Kun spesifikke HTTP-metoder og headers er tillatt.

---

## Miljøvariabler og Sensitive Data

Følgende miljøvariabler må settes i `.env` eller miljøet:

```env
DATABASE_URL=
DATABASE_USER=
DATABASE_PASSWORD=
SPRING_DATABASE_DRIVER=

GMAIL_HOST=
GMAIL_PORT=
GMAIL_USER=
GMAIL_PASSWORD=











# OWASP Top 10 – Sikkerhetsgjennomgang (Backend)

## A01: Broken Access Control –  Kritisk.   ----todo under change
**Status:**  Sårbar

- Alle API-forespørsler er globalt tillatt via `SecurityConfig`:
  ```java
  .anyRequest().permitAll()
  ```
- Ingen bruk av `@PreAuthorize`, `@Secured`, `@RolesAllowed` eller annen eksplisitt tilgangskontroll.
- Ressurseierskap kontrolleres delvis manuelt i service-lag, men er ikke konsekvent.

**Anbefalte tiltak:**
- Bytt til eksplisitt rollebasert og autentiseringsbasert kontroll:
  ```java
  auth
    .requestMatchers("/api/auth/**", "/swagger-ui/**", "/v3/api-docs/**").permitAll()
    .anyRequest().authenticated();
  ```
- Bruk `@PreAuthorize("hasRole('USER')")` og lignende der relevant.
- Sørg for at service-lag validerer ressurs-tilgang mot bruker fra token.

---

## A02: Cryptographic Failures –  Godkjent
**Status:**  Sikker

- Passord lagres med `BCryptPasswordEncoder(12)` – sterk hashing.
- JWT-token brukes for autentisering og rollevalidasjon.
- Ingen svak kryptering (f.eks. MD5/SHA-1) er brukt.
- Ingen logging eller eksponering av passord observert.

**Anbefalte tiltak:**
- Bekreft at JWT-token har utløp og er signert med HS256/RS256.
- Sørg for at hemmelig nøkkel ikke hardkodes.
- HTTPS må være påkrevd i produksjon (utenfor Java-koden).

---

## A03: Injection – Godkjent
**Status:**  Sikker

- Alle SQL-spørringer i `JdbcTemplate` bruker `PreparedStatement` med `?`-parametere.
- Ingen dynamisk string-konkatenasjon med brukerinput i SQL.
- Eksempel:
  ```java
  String sql = "SELECT * FROM food WHERE id = ?";
  jdbcTemplate.query(sql, rowMapper, id);
  ```

**Anbefalte tiltak:**
- Sørg for at alle input-felter valideres (eks. med `@Valid` eller egne validatorer).
- Skriv tester med forsøk på SQL-injeksjon og bekreft korrekt håndtering.

---
