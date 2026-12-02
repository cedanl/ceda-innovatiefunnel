# Skills bij de metrolijn

*Concept · 18 november 2026 · nog niet gebouwd · vooruitblik, geen onderdeel van de eerste versie van de werkwijze*

De metrolijn wordt geen stapel formulieren. Bij CEDA zit de meeste kennis over een project al in de repository: issues, pull requests, commits, documenten. Skills laten een AI-agent die kennis lezen, ontbrekende stukken conversationeel uitvragen en een eerste versie van een artefact opstellen. Het team reviewt en stelt vast. De agent schrijft, de mens beslist.

Een skill vraagt niets verplichts. Wie een stap overslaat, kan dat, met een reden. De skill legt die reden vast.

## Voorziene skills

| Skill | Wat de skill doet | Levert op | Station |
|---|---|---|---|
| Architectuur | Analyseert de repository en stelt vast welke keuzes er in data, domeinmodel en architectuur zijn gemaakt | [3.3 Beslisdocumenten](../artefacten/3.3%20Beslisdocumenten.md) | 3 MVP, doorlopend |
| Dataflow | Leidt uit de repository af welke data het product gebruikt en hoe die loopt, en vraagt per instelling aan wat ontbreekt | [3.4 Dataflowkaart](../artefacten/3.4%20Dataflowkaart.md) | 3 MVP, 4 Beta |
| Privacy | Vraagt uit en toetst wat het product met persoonsgegevens doet, door een privacylens, zodat de instelling haar eigen privacyproces kan doorlopen | Privacydocument uit de [3.7 Privacyreview](../processen/3.7%20Privacyreview.md) | 3 MVP, 4 Beta |
| Gebruik | Stelt de toetsvragen naar echt gebruik, herkent het verschil tussen intentie en gebruik, en stelt voor wat er kan gebeuren als bevestiging ontbreekt | Uitkomst van de [3.6 Gebruikstoets](../processen/3.6%20Gebruikstoets.md) | 3 MVP, 4 Beta |
| Lessen | Vat samen wat er geprobeerd en geleerd is, en wat niet werkte | [3.2 Leerkaart](../artefacten/3.2%20Leerkaart.md) | 3 MVP |
| Aannames | Helpt de grootste aanname te vinden en een toets te ontwerpen | [2.2 Testkaart](../artefacten/2.2%20Testkaart.md) | 2 Verkenning, 3 MVP |
| Gereedheid | Loopt vóór livegang de vragen langs: stabiel, monitoring, foutmeldingen, wie wordt gebeld, rollen, sponsor | [4.2 Gereedheidstoets](../artefacten/4.2%20Gereedheidstoets.md), [4.1 Implementatieafspraak](../artefacten/4.1%20Implementatieafspraak.md) | 4 Beta |
| Beheer | Stelt uit de repository een eerste beheerhandboek op | [4.3 Beheerhandboek](../artefacten/4.3%20Beheerhandboek.md) | 4 Beta |
| Waarde | Vraagt of de waarde van een product in een getal kan, en legt vast waarom niet als dat niet kan | Veld in het [3.5 Poortdocument MVP](../artefacten/3.5%20Poortdocument%20MVP.md) | 3 MVP |
| Positie op de lijn | Leest de repository's van alle projecten en bepaalt per project op welk station het staat en wat er voor de volgende poort nog ontbreekt | Overzicht van de portefeuille | Alle stations |

## Eerste proef, 1 december 2026

De poortwachter Beta heeft uit zichzelf een eerste overzicht gemaakt in de geest van de skill Positie op de lijn: de repository's van CEDA zijn uitgelezen en de producten zijn op de stations van de metrolijn geplaatst, met per product een inschatting bij de drie controlevragen van de poort. De plaatsing is een inschatting uit de repository's en is nog niet door het team nagekeken. De proef laat zien dat de metrolijn als invoer voor een machine bruikbaar is, en dat daarvoor per station vast moet liggen waaraan je herkent dat een product daar staat.

## Hoe skills de werkwijze kennen

Om de goede vragen op het goede moment te stellen, moet de agent de werkwijze kennen: de stations, de werkvragen, de artefacten en de poorten. De metrolijn zelf is daarom de basis voor elke skill. De kennis van het team komt erbij via mutual knowledge management: projectdocumentatie in Git, die mens en machine allebei lezen.

## Open punten

- Welke skill eerst. De architectuur- en de gebruiksskill lijken het meeste op te leveren.
- Hoe het team omgaat met gegenereerde documenten. Het plan is dat het team daarover in december een groepsbesluit neemt.
- Of het overzicht van de portefeuille ook voor de coördinator en voor SURF bruikbaar wordt, in hun eigen taal.
