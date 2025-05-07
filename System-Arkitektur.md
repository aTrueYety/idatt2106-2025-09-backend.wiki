Arkitektur

Denne siden dokumenterer den overordnede systemarkitekturen.

## Lagdelt arkitektur
Systemet følger en klassisk lagdelt arkitektur med følgende lag:

- **Controller** – håndterer HTTP-forespørsler og svar.
- **Service** – inneholder forretningslogikk.
- **Repository** – samhandler med databasen via JDBC.
- **DTO (Data Transfer Object)** – brukes til dataoverføring mellom lag og til/fra frontend.

Hver entitet skal kun snakke med sine respektive medlemmer av lagene over og under, med unntak av **Service** laget hvor det kan samhandles mellom entitetene.

## Diagram
> Sett inn diagram som viser systemets komponenter og samhandling (f.eks. PlantUML eller draw.io).

## Kommunikasjon
- REST-API for hovedanndel av komunikasjon mellom frontend og backend
- WebSocket for sanntid oppdatering mellom mellom frontend og backend
- JDBC for komunikasjon mellom backend og database (MySQL eller H2)
- E-post for 2FA, passord tilbakestilling og notifikasjoner til bruker
