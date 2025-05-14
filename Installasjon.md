# Installasjon

Denne siden forklarer hvordan man setter opp og kjører prosjektet lokalt.

## Backend

### Forutsetninger

Følgende må være installert på maskinen:
- Java 21
- Maven 3.8+
- MySQL 8.1 (Kun nødvendig om man ønsker å benytte en lokal MySQL database)

### Konfigurasjon

Følgende miljøvariabler må settes i `.env` eller miljøet i backend:

```env
#database
DATABASE_URL= Database url. f.eks jdbc:mysql://192.168.0.1:3306/default
DATABASE_USER= Databasebrukeren.
DATABASE_PASSWORD= Databasepassordet til databasebrukeren.
SPRING_DATABASE_DRIVER= Hvilken databasedriver som skal brukes (com.mysql.cj.jdbc.Driver eller org.h2.Driver).
DATABASE_SCHEMA= Hvilken schema databasen skal bruke (default for mysql eller PUBLIC for h2).

#epost
GMAIL_HOST= Epost-serveren som skal benyttes.
GMAIL_PORT= Porten epost serveren kjører på.
GMAIL_USER= Epost-brukernavn.
GMAIL_PASSWORD= Epost-passord.

#turnstile
TURNSTILE_SECRET_KEY= Den hemmelig nøkkelen du får når du setter opp turnstile.

#diverse
CORS_ALLOWED_ORIGINS= Hvilke cross-orgins som er tillatt. Lokalt er dette localhost:3000.
FRONTEND_URL= Hva url-en til frontend er. Lokalt er dette localhost:3000.
```

### Bygging og kjøring

#### Utvikling

```bash
mvn spring-boot:run
```

#### Produksjon
```bash
mvn clean package
java -jar {pakkenavn (backend-0.0.1-SNAPSHOT.jar)}
```

#### Testmiljø
Man kan også starte backend-applikasjonen i et testmiljø med testdata og lokal h2-database ved å kjøre:
```bash
mvn spring-boot:run -Ptest-e2e -Dspring-boot.run.profiles=test-e2e
````

Man kan også kjøre en bygget applikasjon i testmiljøet med:
```bash
java -jar {pakkenavn (backend-0.0.1-SNAPSHOT.jar)} --spring.profiles.active=test-e2e
```

Backend kjører som standard på `http://localhost:8080`.
## Frontend

### Forutsetninger

Følgende må være installert på maskinen:
- Node.js 18.18+
- npm 9+

### Konfigurasjon

Følgende miljøvariabler må settes i `.env` eller miljøet i frontend;
```env
#autentisering
NEXTAUTH_URL= URLen nettsiden er hostet på.
NEXTAUTH_SECRET= Hemmelig nøkkel. En lett måte å generere en på er med med `npx auth secret`.

#Apikonfigurasjon
NEXT_PUBLIC_API_URL= Hva URLen til backend er.
NEXT_PUBLIC_USE_HTTPS= Sett til `true` om backend benytter https.

#Turnstile
NEXT_PUBLIC_TURNSTILE_SITEKEY= Den offentlige sidenøkkelen generert når du setter opp turnstile .
```

### Bygging og kjøring

Uavhengig om man skal kjøre en utviklings- eller produksjonsserver må man installere avhengigheter med:
```bash
npm i
```

#### Utvikling

```bash
npm run dev
```

#### Produksjon

Bygg prosjektet

```bash
npm run build 
```

Start prosjektet

```bash
npm run build 
```

Alternativt kan applikasjonen startes med `npx next start`.

Frontend kjører som standard på `http://localhost:3000`, men port kan spesifiseres i en bygget applikasjon med `npx next start -p {portnummer}`.

