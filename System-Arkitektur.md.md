Arkitektur

Denne siden dokumenterer den overordnede systemarkitekturen.

## Lagdelt arkitektur
Systemet følger en klassisk lagdelt arkitektur med følgende lag:

- **Controller** – håndterer HTTP-forespørsler og svar.
- **Service** – inneholder forretningslogikk.
- **Repository** – samhandler med databasen via JDBC.
- **Mapper** – konverterer mellom entiteter og DTO-er.
- **DTO (Data Transfer Object)** – brukes til dataoverføring mellom lag og til/fra frontend.

## Diagram
> Sett inn diagram som viser systemets komponenter og samhandling (f.eks. PlantUML eller draw.io).

## Kommunikasjon
- Mellom frontend (Vue/React) og backend (REST-API)
- Mellom backend og database (MySQL eller H2 via JDBC)

## Andre komponenter
- Bildehåndtering
- WebSocket (hvis brukt)
- Meldingssystem
- Vipps-integrasjon
