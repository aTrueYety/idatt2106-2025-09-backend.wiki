# 🧩 Klassediagram

Denne siden dokumenterer klassediagrammene for systemet, og forklarer hvordan de ulike klassene henger sammen.

## 📌 Hva er et klassediagram?

Et klassediagram er en grafisk fremstilling av klasser, deres attributter, metoder og relasjoner. Det er en sentral del av UML (Unified Modeling Language) og gir oversikt over strukturen i objektorienterte systemer.

---

## 🧱 Struktur i vårt prosjekt

Systemet er basert på lagdelt arkitektur med klasser fordelt i:

- `model/` – domeneobjekter (f.eks. `User`, `Item`, `Message`)
- `dto/` – dataoverføringsobjekter (f.eks. `ItemRequest`, `UserResponse`)
- `service/` – forretningslogikk
- `controller/` – REST-endepunkter
- `mapper/` – konvertering mellom `model` og `dto`

---

## 📷 Diagram

> Sett inn UML-klassediagram her (eksportert fra IntelliJ, draw.io eller PlantUML).

Eksempel:

```
+-------------------+       1       *       +-------------------+
|      User         |---------------------->|       Item        |
+-------------------+                       +-------------------+
| - id: Long        |                       | - id: Long        |
| - email: String   |                       | - title: String   |
| - favorites: List |                       | - seller: User    |
+-------------------+                       +-------------------+
```

---

## 🔄 Relasjoner

- En `User` kan ha mange `Items` (én-til-mange)
- En `Item` kan ha mange bilder (`ItemImage`)
- En `User` kan favorisere mange `Items` (mange-til-mange)
- En `Message` er koblet til både sender, mottaker og `Item`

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
