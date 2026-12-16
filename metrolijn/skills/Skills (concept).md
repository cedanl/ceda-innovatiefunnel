# Skills bij de metrolijn

*Concept · 18 november 2026, bijgewerkt op 16 december 2026 · de eerste skills zijn gebouwd, de voorziene skills in de tabel hieronder nog niet*

De metrolijn wordt geen stapel formulieren. Bij CEDA zit de meeste kennis over een project al in de repository: issues, pull requests, commits, documenten. Skills laten een AI-agent die kennis lezen, ontbrekende stukken conversationeel uitvragen en een eerste versie van een artefact opstellen. Het team reviewt en stelt vast. De agent schrijft, de mens beslist.

Een skill vraagt niets verplichts. Wie een stap overslaat, kan dat, met een reden. De skill legt die reden vast.

## Wat er is gebouwd (stand 14 december 2026)

De MKM-ontwikkelaar heeft in december de ceda-wiki opgezet: een besloten repository waarin het team de projectdocumentatie langs de metrolijn bijhoudt, gebouwd op het MKM-sjabloon van het team kennisinfrastructuur bij Npuls. De pagina's van de metrolijn staan daar als bron voor de skills. Drie skills volgen de lijn:

| Skill | Wat de skill doet | Waar op de lijn |
|---|---|---|
| instap-project | Neemt een lopend project op, op het station waar het nu staat, zonder eerdere poortbesluiten achteraf vast te leggen. Zet de controlevragen van de eerstvolgende poort klaar als punten om in te halen | 2 Verkenning tot en met 6 Beheer |
| open-project | Legt poort 1 vast als een signaal doorgaat: een projectpagina, het [1.3 Initiatiedocument](../artefacten/1.3%20Initiatiedocument.md) en het poortbesluit | Poort 1 |
| poortbesluit | Legt een besluit bij poort 2 tot en met 5 vast in de vorm van het [0.1 Poortdocument](../artefacten/0.1%20Poortdocument.md), met de drie controlevragen | Poort 2 tot en met 5 |

Daarnaast zijn er skills voor het werk eromheen: notities en overlegverslagen verwerken, delen met de wiki, en een overzicht van de lijn dat na elke wijziging opnieuw wordt gemaakt.

De opzet volgt het uitgangspunt van deze pagina. De agent schrijft een concept, de bijdrager leest het na en kiest wat gedeeld wordt, en de curator van de wiki voegt het samen.

Wat nog niet is gedaan: instap-project is op één lopend project gedraaid, op station 2 Verkenning. De andere stations en de skills open-project en poortbesluit zijn, voor zover bekend, nog niet met een echt project doorlopen. De werksessie van 17 december is daarvoor bedoeld.

## Voorziene skills

*Nog niet gebouwd.*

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

De proef is daarna uitgewerkt tot een app, in een besloten repository van CEDA. Volgens de beschrijving bij die app bundelt de app de repository's van CEDA tot producten, en laat de app per controlevraag zien of het antwoord in de repository aanwezig is, deels aanwezig is, werk vraagt of een gesprek vraagt. De plaatsing is nog niet door het team nagekeken.

## Hoe skills de werkwijze kennen

Om de goede vragen op het goede moment te stellen, moet de agent de werkwijze kennen: de stations, de werkvragen, de artefacten en de poorten. De metrolijn zelf is daarom de basis voor elke skill. De kennis van het team komt erbij via mutual knowledge management: projectdocumentatie in Git, die mens en machine allebei lezen.

In de ceda-wiki staat een kopie van de metrolijn met de stand van 30 november. De wijzigingen van 2 en 16 december staan daar nog niet in.

## Open punten

- Welke van de voorziene skills eerst. De architectuur- en de gebruiksskill lijken het meeste op te leveren.
- Eén bron voor de werkwijze. De metrolijn staat nu op twee plekken: in deze documentatie en als kopie in de ceda-wiki. Welke de bron is en hoe de andere wordt bijgewerkt, is niet afgesproken.
- Twee overzichten van de lijn: één uit de repository's (de app) en één uit de pagina's van de wiki die een mens heeft bevestigd. Hoe die zich tot elkaar verhouden, is nog niet besproken.
- De rol trekker bij CEDA bleek bij de eerste test lastig in te vullen bij een project dat CEDA zonder vraag van een instelling begon.
- Hoe het team omgaat met gegenereerde documenten. Het voornemen van de kwartiermaker om dit in december als groepsbesluit voor te leggen, is niet uitgevoerd: het is als open punt overgedragen.
- Of het overzicht van de portefeuille ook voor de coördinator en voor SURF bruikbaar wordt, in hun eigen taal.
