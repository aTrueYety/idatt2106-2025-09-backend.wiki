# Sikkerhet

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

- Token sendes som URL-parameter `/ws?token=<jwt>`
- `WebSocketAuthHandshakeInterceptor` validerer token og legger bruker-ID i konteksten.
- Tilgang kontrolleres på server via STOMP-topic-ruting.

Sekvensdiagram av ws oppkobling mot posisjonsdelingsendepunktet:

![sekvensdiagram-ws-oppkobling](https://github.com/user-attachments/assets/ff6699bf-9923-4bec-bf4d-9b4cdb6ed25b)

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

## Miljøvariabler og sensitiv Data

Følgende miljøvariabler må settes i `.env` eller miljøet i backend:

```env
#database
DATABASE_URL= Database url. f.eks jdbc:mysql://192.168.0.1:3306/default
DATABASE_USER= Databasebrukeren
DATABASE_PASSWORD= Databasepassordet til databasebrukeren
SPRING_DATABASE_DRIVER= Hvilken databasedriver som skal brukes (com.mysql.cj.jdbc.Driver eller org.h2.Driver)
DATABASE_SCHEMA= Hvilken schema databasen skal bruke (default for mysql eller PUBLIC for h2)

#epost
GMAIL_HOST= Epost-serveren som skal benyttes
GMAIL_PORT= Porten epost serveren kjører på
GMAIL_USER= Epost-brukernavn
GMAIL_PASSWORD= Epost-passord

#turnstile
TURNSTILE_SECRET_KEY= Den hemmelig nøkkelen du får når du setter opp turnstile.

#diverse
CORS_ALLOWED_ORIGINS= Hvilke cross-orgins som er tillatt. Lokalt er dette localhost:3000.
FRONTEND_URL= Hva url-en til frontend er. Lokalt er dette localhost:3000.
```

Følgende miljøvariabler må settes i `.env` eller miljøet i frontend;
```env
#autentisering
NEXTAUTH_URL= URLen nettsiden er hostet på.
NEXTAUTH_SECRET= Hemmelig nøkkel. En lett måte å generere en på er med med npx auth secret.

#Apikonfigurasjon
NEXT_PUBLIC_API_URL= Hva URLen til backend er
NEXT_PUBLIC_USE_HTTPS= Sett til `true` om backend benytter https.

#Turnstile
NEXT_PUBLIC_TURNSTILE_SITEKEY= Den offentlige sidenøkkelen generert når du setter opp turnstile 
```

## Frontendautentisering
For autentisering i frontend brukes [next-auth](https://next-auth.js.org/). Når en bruker logger seg inn sender next-serveren en forespørsel til backend om token, før det genereres en sesjon. I denne sesjonen lagres tokenen fra backend, som videre sendes med i hver forespørsel. Dette betyr at alle api-kall til backenden kan både skje på klient- eller serverside, noe som videre også er viktig for lastetid og sikkerhet.





