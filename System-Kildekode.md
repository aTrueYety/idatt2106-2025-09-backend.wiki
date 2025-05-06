# Kildekode

Denne siden dokumenterer kildekoden for backend-systemet og beskriver hvordan prosjektet er strukturert i henhold til god praksis og kravene i prosjektet. Koden er skrevet i Java og følger Google Checkstyle og Javadoc-konvensjoner. Alle tjenester er implementert med REST og WebSocket.

---

## Backend-struktur

Prosjektet er strukturert i et **lagdelt arkitektur**-mønster med følgende pakker:

- `config` – inneholder Spring-konfigurasjoner (f.eks. sikkerhet, WebSocket, CORS).
- `controller` – håndterer HTTP-forespørsler og eksponerer REST-endepunkter.
- `exception` – tilpassede exception-klasser og håndtering.
- `mapper` – mapper mellom modeller og DTO-er, manuelt implementert.
- `model`:
  - `base` – database-entiteter.
  - `request` – DTO-er for innkommende forespørsler.
  - `response` – DTO-er for svar.
  - `update` – DTO-er for oppdateringsforespørsler.
- `repository` – grensesnitt for datatilgang med JDBC.
- `service` – forretningslogikk og kommunikasjon med repository.
- `websocket` – tjenester og konfigurasjon for STOMP/WebSocket.
- `util` – hjelpeklasser, f.eks. validering.

---

## Eksempel: FoodType-funksjonalitet

**Controller:**  
`FoodTypeController.java` håndterer REST-endepunkter på `/api/food-types`, inkludert oppretting, oppdatering, sletting og søk.

**Service:**  
`FoodTypeService.java` inneholder forretningslogikk og datatilgang via `FoodTypeRepository`.

**Mapper:**  
`FoodMapper.java` og `FoodTypeMapper.java` mapper mellom entiteter og DTO-er.

**DTO-er:**
- `FoodTypeRequest.java` – brukes for opprettelse og oppdatering.
- `FoodTypeResponse.java` – brukes som svarobjekt til klient.

**Repository:**  
Bruker JDBC og håndterer SQL direkte.

---

## Swagger (OpenAPI)

Alle REST-endepunkter dokumenteres automatisk gjennom Swagger, tilgjengelig på:

```
http://localhost:8080/swagger-ui/index.html
```

---

## WebSocket

WebSocket brukes for:
- **Kartobjekter**: Publisering av `created`, `updated`, og `deleted` via `/topic/map-object/all`.
- **Lokasjonsdeling**: Publiseres per husholdning via `/topic/location/{householdId}`.
- **Hendelser**: Sendes over `/topic/events`.

Autentisering skjer via JWT i query-param (`?token=...`) og valideres via `WebSocketAuthHandshakeInterceptor`.

---

## Logging og sikkerhet

- Logger: Bruker `SLF4J` (`LoggerFactory.getLogger(...)`)
- Sikkerhet: JWT-token valideres i `JwtService`, med støtte for `isAdmin` og `isSuperAdmin`.

---

## Kodekonvensjoner

- **Google Java Style Guide**
- **Javadoc** på alle klasser og metoder.
- **Lombok** brukes for å redusere boilerplate i modellklasser.

---

## Tester

 Backend følger teststruktur i `src/test/java`  
 **TODO**: Fullføre enhetstester og integrasjonstester.

---

## Frontend-kode

Frontend er ikke inkludert i dette repoet. Følgende struktur forventes:

- `src/components` – gjenbrukbare komponenter
- `src/pages` – rutesider
- `src/services` – API-kall
- `src/assets` – bilder, stilark osv.

 **TODO:** Frontend-kildekode skal dokumenteres separat når den er tilgjengelig.

---

## Oppsummering

Kildekoden er strukturert for skalerbarhet, med tydelig separasjon mellom ansvar. Systemet følger moderne praksis for RESTful design og sikker WebSocket-kommunikasjon med JWT-autentisering.
