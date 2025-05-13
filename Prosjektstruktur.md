# Prosjektstruktur

Denne siden gir en strukturert oversikt over mappestruktur, viktige filer og organisering av backend og frontend i prosjektet.

---

##  Oversikt

Prosjektet er organisert i to hoveddeler:
- **Backend** – Java 21, Spring Boot 3, JDBC, Flyway, REST
- **Frontend** – React - tbd
- **Dokumentasjon og testing** er integrert i egne mapper

---

##  Backend (Spring Boot)

### Mappestruktur

```
.
└── src
    ├── main
    │   ├── java
    │   │   └── no
    │   │       └── ntnu
    │   │           └── idatt2106
    │   │               └── backend
    │   │                   ├── config
    │   │                   ├── controller
    │   │                   ├── exception
    │   │                   ├── model
    │   │                   │   ├── base
    │   │                   │   ├── request
    │   │                   │   ├── response
    │   │                   │   └── update
    │   │                   ├── repository
    │   │                   ├── service
    │   │                   │   └── mapper
    │   │                   ├── util
    │   │                   └── websocket
    │   └── resources
    └── tests
```

Sentrale mapper med beskrivelse av innhold:

| Filsti                 | Beskrivelse                    |
|------------------------|--------------------------------|
| src/main               | Kildekode og ressurser         |
| ../controller          | Controller klasser             |
| ../service             | Service klasser                |
| ../repository          | Repository klasser             |
| ../model/base          | Entitetsklasser                |
| ../model/request       | Forespørsler fra frontend      |
| ../model/response      | Responser til frontend         |
| ../model/update        | Forespørsler om oppdateringer  |
| ../service/mapper      | Klasser for å lett mappe requests og update model objekter til base, og base til response |
| ../exception           | Exception håndtering           |
| ../config              | Konfigurasjon til backend      |
| ../util                | Diverse hjelpefunksjoner       |

### Rammeverk
- **[Spring Boot](https://spring.io/projects/spring-boot)**: Java-Rammeverk for utvikling av Spring-baserte applikasjoner.

### Avhengigheter
- **[Project lombok](https://mvnrepository.com/artifact/org.projectlombok/lombok)**: Java bibilotek men annotasjoner som tillater automatisk generering av boilerplate kode som getters og setters.
- **[Dotenv Java](https://github.com/cdimascio/dotenv-java)**: Bibliotek for å bruke miljøvariabler.
- **[JJWT](https://github.com/jwtk/jjwt)**: Bibliotek for generering og verifisering av JSON Web Tokens.
- **[MySQL Connector](https://dev.mysql.com/doc/connector-j/en/)**: MySQL JDBC Driver
- **[SpringDoc](https://springdoc.org/)**: Dokumentasjon for endepunkter
- **[H2](https://h2database.com/html/main.html)**: Testdatabase
- **[FlyWay](https://www.red-gate.com/products/flyway/)**: Oppdatere database med migrasjoner.

Alle avhengigheter i prosjekter ligger definert i [pom.xml](https://github.com/aTrueYety/idatt2106-2025-09-backend/blob/dev/pom.xml).

### Byggesystem
- **[Maven](https://maven.apache.org/)**: Bygge backend
---

## Frontend

### Mappestruktur

```
.
├── cypress
│   ├── e2e
├── public
└── src
    ├── actions
    ├── app
    ├── components
    │   └── ui
    │       └── form
    ├── types
    └── util
```

Mappestrukturen inneholder et par sentrale mapper:

| Filsti                 | Beskrivelse                    |
|------------------------|--------------------------------|
| cypress/e2e            | Ende-til-ende tester           |
| public.                | Offentlige filer f.eks bilder  |
| src                    | kildekode                      |
| src/actions            | Alle API-kall                  |
| src/app                | Sider                          |
| src/components         | Gjenbrukbare react-komponenter |
| src/components/ui      | UI-komponenter                 |
| src/components/ui/form | Form-komponenter               |
| src/types              | Typedeklarasjoner              |
| src/util               | Diverse hjelpefunksjoner       |


### Rammeverk
Frontenden bruker diverse rammeverk:
- **[React](https://react.dev/)**: Komponentorientert Javascript frontendrammeverk.
- **[Next.js](https://nextjs.org/)**: Fullstack react metarammeverk med støtte for blant annet SSR og HTML-streaming.
- **[Tailwindcss](https://tailwindcss.com/)**: CSS-rammeverk for å skrive CSS-klassenavn direkte i react-kode.

### Biblioteker
I tillegg til rammeverkene brukes det mange biblioteker. De mest sentrale inkluderer:
- **[TanStack Query](https://tanstack.com/query/latest)**: Tilstandshåndteringsbibliotek for henting og mutering av data fra backend.
- **[TanStack Form](https://tanstack.com/form/latest)**: Tilstandshåndteringsbibliotek for html skjemaer.
- **[Zod](https://zod.dev/)**: html skjemavalideringsbibliotek.
- **[Radix](https://www.radix-ui.com/primitives)**: Ustilte React UI komponenter.
- **[Next-auth](https://next-auth.js.org/)**: Autentisering.
- **[Stompjs](https://github.com/stomp-js/stompjs)**: Websocket tilkoblinger.
- **[React-map-gl](https://visgl.github.io/react-map-gl/)**: Kartvisning.

Alle biblioteker brukt ligger definert i [package.json](https://github.com/nikolaitandberg/idatt2106-2025-09-frontend/blob/dev/package.json).

### Eksterne programmer
For å kunne kjøre og bygge prosjektet kreves det også noen eksterne programmer:
- **[Node.js](https://nodejs.org/en)**: Kjøre frontend-serveren.
- **[Npm](https://www.npmjs.com/)**: Installere nødvendige pakker og kjøre frontend-serveren.


