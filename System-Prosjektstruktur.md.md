# 📂 Prosjektstruktur

Denne siden gir en strukturert oversikt over mappestruktur, viktige filer og organisering av backend og frontend i prosjektet.

---

## 🧠 Oversikt

Prosjektet er organisert i to hoveddeler:
- **Backend** – Java 21, Spring Boot 3, JDBC, Flyway, REST
- **Frontend** – Vue 3 (eller React), med Axios, Pinia, komponentstruktur
- **Dokumentasjon og testing** er integrert i egne mapper

---

## ☕ Backend (Spring Boot)

```plaintext
backend/
├── src/
│   ├── main/
│   │   ├── java/no/navn/prosjekt/
│   │   │   ├── controller/         # REST-endepunkter (eks. ItemController)
│   │   │   ├── service/            # Forretningslogikk (eks. ItemService)
│   │   │   ├── repository/         # JDBC-repositories (eks. ItemRepositoryImpl)
│   │   │   ├── dto/                # Data Transfer Objects (Request/Response)
│   │   │   ├── mapper/             # Mapper mellom model og dto
│   │   │   ├── model/              # Entiteter (eks. Item, User, Category)
│   │   │   └── config/             # Spring-konfigurasjon, Security, WebSocket, etc.
│   │   └── resources/
│   │       ├── application.properties   # Konfigurasjon av port, DB etc.
│   │       ├── db/migration/           # Flyway SQL-scripts (V1__init.sql ...)
│   │       └── static/uploads/         # Bilder lastet opp av brukere
│   └── test/
│       ├── java/no/navn/prosjekt/
│       │   ├── repository/             # JDBC-tester (med H2)
│       │   ├── service/                # Enhetstester med Mockito
│       │   └── controller/             # WebMvcTest og integrasjonstester
