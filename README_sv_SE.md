Read this in: [English](README.md) | [Svenska](README_sv_SE.md)


# DMS Frontend

## Om projektet

DMS Frontend är ett open source-projekt som demonstrerar hur en modern webbapplikation utvecklad i Angular kan paketeras och driftsättas på Nuxeo Platform, en plattform för dokument- och innehållshantering (DMS/ECM).

Projektet visar hur ett verksamhetsanpassat användargränssnitt kan utvecklas fristående från Nuxeo och därefter distribueras som ett Nuxeo Marketplace Package.

En central princip är att frontendutvecklingen kan ske med Angulars ordinarie verktyg och arbetsflöden, utan att påverkas av paketeringen för Nuxeo.

## Teknik och arkitektur

Projektet använder följande tekniker:

- **Angular:** Utveckling av användargränssnitt.
- **Nuxeo Platform:** Plattform för distribution av webbapplikationen.
- **Java JDK 21:** Java-miljö för byggprocessen.
- **Apache Maven:** Byggverktyg och paketering.
- **Nuxeo Marketplace Package:** Paketering för installation i Nuxeo.

Projektet är uppdelat i två huvudsakliga moduler:

- **`dms-frontend-web`** – Angular-baserad webbapplikation.
- **`dms-frontend-package`** – Paketering och distribution till Nuxeo.

Lösningen är avsedd för klientrenderade webbapplikationer (*Client-Side Rendering*).

> **Observera:** Server-Side Rendering (SSR) kräver en separat Node.js/Express-server.

## Förutsättningar

För att bygga projektet krävs:

- Java JDK 21
- Apache Maven
- Tillgång till nödvändiga Maven-beroenden

Vissa beroenden hämtas från privata Maven-repositoryn hos TeamNordiq och kräver autentisering.

## Installation och byggning

### 1. Klona projektet

```bash
git clone https://github.com/dms30-diarium/dms-frontend.git
cd dms-frontend
```

### 2. Konfigurera Maven

Innan byggprocessen startas behöver eventuella privata Maven-repositoryn konfigureras i:

```text
~/.m2/settings.xml
```

### 3. Bygg projektet

Bygg projektet med Maven:

```bash
mvn clean install
```

## Användningsområden

Projektet kan användas som teknisk referens för:

- Utveckling av anpassade användargränssnitt för Nuxeo.
- Integration av Angular-applikationer med Nuxeo Platform.
- Paketering och distribution av webbapplikationer via Nuxeo Marketplace.
- Utveckling av frontendkomponenter för dokument- och ärendehanteringslösningar.

## Projektets omfattning

DMS Frontend är främst ett tekniskt exempel på paketering och driftsättning av Angular-applikationer inom Nuxeo.

Projektet ska inte betraktas som ett komplett dokument- eller ärendehanteringssystem, utan som en utgångspunkt för vidareutveckling av verksamhetsanpassade lösningar.

## Källkod

Projektets källkod finns på GitHub:

[dms30-diarium/dms-frontend](https://github.com/dms30-diarium/dms-frontend.git)

## Licens

Projektet är publicerat på GitHub och avsett att kunna användas och vidareutvecklas av andra utvecklare.

> **OBS:** Projektets licens behöver fastställas och dokumenteras.
>
> Ange vilken licens som gäller och lägg till en `LICENSE`-fil i projektets rotkatalog.
>
> Att ett projekt är publikt på GitHub innebär inte automatiskt att det är licensierat som open source.

## Bidra till projektet

Bidrag till projektets vidareutveckling är välkomna.

Du kan bidra genom att:

- Rapportera fel.
- Föreslå förbättringar.
- Utveckla nya funktioner.
- Förbättra dokumentationen.

### Så här bidrar du

1. Skapa en **fork** av projektet på GitHub.
2. Skapa en ny **branch** för dina ändringar.
3. Genomför och testa dina ändringar.
4. Skapa en **Pull Request** med en tydlig beskrivning av ändringarna.

### Rapportera fel och föreslå förbättringar

Använd GitHub Issues för att:

- Rapportera buggar och tekniska problem.
- Föreslå nya funktioner eller förbättringar.
- Diskutera tekniska lösningar och utvecklingsidéer.
- Föreslå förbättringar av dokumentationen.

Beskriv gärna:

- **Problemet:** Vad fungerar inte som förväntat?
- **Steg för att återskapa:** Hur kan problemet reproduceras?
- **Förväntat resultat:** Vad borde hända?
- **Faktiskt resultat:** Vad händer i stället?

Alla bidrag bör följa projektets befintliga kodstruktur och utvecklingsprinciper.

