#  Klassediagram

Denne siden dokumenterer klassediagrammene for systemet, og forklarer hvordan de ulike klassene henger sammen.



---

##  Struktur i vårt prosjekt

Systemet er basert på lagdelt arkitektur med klasser fordelt i:

- `model/` – domeneobjekter (f.eks. `User`, `Item`, `Message`)
- `dto/` – dataoverføringsobjekter (f.eks. `ItemRequest`, `UserResponse`)
- `service/` – forretningslogikk
- `controller/` – REST-endepunkter
- `mapper/` – konvertering mellom `model` og `dto`

---

## Diagram

> todo - Sett inn UML-klassediagram her (eksportert fra IntelliJ, draw.io eller PlantUML).


```


---

##  Relasjoner

-todo sett in ER diagrammet

---

## Generering av diagrammer

Du kan bruke følgende verktøy for å lage klassediagrammer:

- [PlantUML](https://plantuml.com/class-diagram)
- IntelliJ IDEA (Code → Diagrams → Show Diagram)
- draw.io eller Lucidchart

---

## Klassestruktur i kode

- Alle entiteter er annotert med `@Entity`
- Alle DTO-er er POJO-er uten logikk
- Mapper implementerer statiske metoder (eller bruker MapStruct)
