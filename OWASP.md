
# OWASP Top 10 – Sikkerhet (Backend)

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