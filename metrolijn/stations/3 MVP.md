# 3 MVP

*Concept · bijgewerkt op 2 december 2026 met een voorstel voor stoppen · werkvraag: werkt het, en wil iemand het?*

In station MVP bouwt CEDA een eerste ruwe versie, om de aanname uit Verkenning te toetsen. De code is speelcode: die mag weg en gaat niet mee naar Beta. Wat wel meegaat, zijn de lessen, de keuzes in data en architectuur, en de bevestiging dat iemand het product echt gaat gebruiken.

Het grootste risico van dit station is niet technisch. Instellingen zijn snel enthousiast en haken graag aan, maar intentie is geen gebruik. De vraag die het station moet beantwoorden, is of een instelling het product morgen in haar werk gebruikt, of aan het bestuur laat zien. Pas dan is de investering in Beta verantwoord.

Bij CEDA is de repository het levende document van een MVP. Issues, pull requests, commits, de README en documenten over privacy en data staan daar al. Dit station voegt daarom weinig nieuwe documenten toe. Het meeste wat nodig is, kan uit de repository worden afgeleid en hoeft alleen door mensen te worden gereviewd.

## Wat er gebeurt

1. **Bouwen in de repository.** Het team bouwt de MVP. Feedback wordt een GitHub-issue; een groter voorstel wordt een pitch.
2. **Pull requests reviewen.** Een collega reviewt elke pull request, om te controleren en om elkaar op de hoogte te houden. Dit is het bestaande ritueel waar artefacten aan kunnen hangen.
3. **Demo's en vragen met gebruikers.** Het team laat de MVP zien aan gebruikers bij de instellingen en stelt vooraf voorbereide vragen. Interne demo's horen bij de How Do You Do's.
4. **De aanname toetsen.** Wat Verkenning als aanname opleverde, wordt met de MVP getoetst. Is in Verkenning de [2.2 Testkaart](../artefacten/2.2%20Testkaart.md) ingevuld, dan helpt die daarbij. Werken met aannames is nieuw voor het team.
5. **Privacy meenemen.** Privacy speelt vanaf het begin. De meeste tools draaien lokaal bij de gebruiker. Vóór de poort volgt de [3.7 Privacyreview](../processen/3.7%20Privacyreview.md).
6. **Gebruik toetsen.** Vóór de poort volgt de [3.6 Gebruikstoets](../processen/3.6%20Gebruikstoets.md): wil iemand het, en gaat die het ook gebruiken?
7. **De repository lezen.** De [3.8 Reporeview](../processen/3.8%20Reporeview.md) haalt uit de repository wat er geleerd en besloten is: de [3.2 Leerkaart](../artefacten/3.2%20Leerkaart.md), de [3.3 Beslisdocumenten](../artefacten/3.3%20Beslisdocumenten.md) en de [3.4 Dataflowkaart](../artefacten/3.4%20Dataflowkaart.md).
8. **De poort.** Bij de poort ligt het [3.5 Poortdocument MVP](../artefacten/3.5%20Poortdocument%20MVP.md), met een demo.

## De drie controlevragen bij poort 3, van MVP naar Beta

De drie dingen bij poort 3 (voorstel): **gebruiker, fundament, data.** De data is de olie, het fundament is de machine.

| | Controlevraag | Waar staat het antwoord | Wat als ja telt (voorstel) | Hoe het antwoord er komt |
|---|---|---|---|---|
| 1 Gebruiker | Wie gebruikt dit morgen, en waarvoor? | Buiten de repository, in een gesprek met de instelling | Een gebruiker noemt een concreet moment en een concrete taak. Belangstelling of de wens om op de hoogte te blijven telt niet. Blijft het stil na de afgesproken termijn en één herinnering, dan telt dat als nee. | Met de [3.6 Gebruikstoets](../processen/3.6%20Gebruikstoets.md) |
| 2 Fundament | De code mag weg. Werkte het, en op welk fundament bouwen we Beta? | In de repository: issues, pitches, pull requests en commits | De uitkomst van de toets staat erbij: wat werkte en wat niet. De keuzes in architectuur en domeinmodel staan op een rij. Een collega heeft ze gereviewd. | Met de [3.8 Reporeview](../processen/3.8%20Reporeview.md), die de [3.2 Leerkaart](../artefacten/3.2%20Leerkaart.md) en de [3.3 Beslisdocumenten](../artefacten/3.3%20Beslisdocumenten.md) oplevert |
| 3 Data | Welke data loopt waarheen, en kan de instelling daarmee haar eigen privacyproces in? | In de repository: de documenten over data en privacy | Per instelling is bekend welke data uit welke bron komt. Er ligt een privacydocument waarmee de instelling verder kan. | Met de [3.4 Dataflowkaart](../artefacten/3.4%20Dataflowkaart.md) en de [3.7 Privacyreview](../processen/3.7%20Privacyreview.md) |

Een vraag mag bewust worden overgeslagen, met een reden erbij.

## Het moment

De controlevragen zouden bij de demo vóór de poort kunnen horen. In het gesprek van 18 november bleek dat demo's bij CEDA het ritme bepalen. De review van pull requests heeft geen vast moment en wordt onder tijdsdruk soms overgeslagen.

## Het besluit

De controlevragen zeggen of alles er is. Het besluit zelf vraagt daarnaast om:

- **Wie zegt ja.** Bij deze poort liggen ja en nee bij de coördinator én SURF. Het mandaat bij de instellingen verschilt per project. *Nog te bevestigen.*
- **De prognose voor Beta.** Welke instellingen, wie er nodig is, en een grove inschatting van de tijd.
- **De waarde.** In een getal als dat kan, met de reden als dat niet kan.
- **Uitkomsten.** Door naar Beta, terug om de MVP aan te passen, zijspoor, of stoppen.
- **Vastleggen.** In het [3.5 Poortdocument MVP](../artefacten/3.5%20Poortdocument%20MVP.md), dat de vorm van het [0.1 Poortdocument](../artefacten/0.1%20Poortdocument.md) volgt.

## Stoppen en stopsignalen (voorstel)

*Voorstel van 2 december 2026, na het reviewgesprek met de poortwachter MVP. Nog niet met het team besproken. De aantallen en termijnen zijn een voorbeeld; de keuze is aan het team en de coördinator.*

In het reviewgesprek kwam de vraag op wanneer een MVP stopt: na de derde demo of na de tiende, en onder welke voorwaarden een project eruit stapt. Dit voorstel heeft drie delen.

**1. Vooraf een uiterste moment afspreken.** Bij poort 2 staat in het besluit het uiterste moment voor poort 3: een datum, of een aantal demo's. Op dat moment wordt de poort gehouden, ook als de MVP niet af is. De uitkomst kan dan nog steeds door of terug zijn. Ter overweging: verlengen kan één keer, met een reden, en alleen via de poort.

**2. Onderweg letten op stopsignalen.** Voor elk project dezelfde vijf:

| Signaal | Wanneer het aan staat (voorbeeld) | Waar het te zien is |
|---|---|---|
| Gebruiker | Na de tweede demo noemt geen gebruiker een concreet moment en een concrete taak | [3.6 Gebruikstoets](../processen/3.6%20Gebruikstoets.md) |
| Reactie | De instelling reageert niet binnen de afgesproken termijn, ook niet na één herinnering | Het contact met de instelling |
| Aanname | De aanname die de MVP moest toetsen, is weerlegd | [2.2 Testkaart](../artefacten/2.2%20Testkaart.md) of [3.2 Leerkaart](../artefacten/3.2%20Leerkaart.md) |
| Voorwaarden | De data komt niet, of de kartrekker is weg | De antwoorden van poort 2 op Data en Kartrekker |
| Uiterste moment | Het afgesproken moment voor poort 3 is voorbij | Het [0.1 Poortdocument](../artefacten/0.1%20Poortdocument.md) van poort 2 |

Eén signaal wordt genoteerd. Bij twee signalen volgt een gesprek tussen de trekker bij CEDA, de portfolio- en projectmanager en de aanvrager. Dat gesprek levert een aanpassing op, of poort 3 wordt naar voren gehaald. Is het uiterste moment voorbij, dan volgt altijd poort 3. Een signaal leidt tot een gesprek; het besluit om te stoppen valt alleen bij de poort.

De portfolio- en projectmanager zou de signalen kunnen bijhouden voor alle projecten, in één overzicht dat het hele team kan zien. In het begin kijkt de coördinator mee, zodat een signaal bij elk project op dezelfde manier wordt gelezen.

Signalen kunnen ook impliciet zijn: ze staan dan niet in een overzicht, maar zijn af te lezen aan wat er in de repository wel en niet gebeurt. Op termijn zou een skill bij controlevraag 2 Fundament die signalen eruit kunnen filteren en melden, zodat erop gehandeld kan worden. Die skill is nog niet gebouwd (zie [Skills](../skills/Skills%20%28concept%29.md)).

**3. Stoppen als volwaardige uitkomst.** Bij stoppen wordt de [3.2 Leerkaart](../artefacten/3.2%20Leerkaart.md) ook ingevuld, zodat de lessen blijven. In het poortdocument staat wie de instelling informeert. Het onderwerp gaat terug naar de [1.2 Signaallijst](../artefacten/1.2%20Signaallijst.md) als zijspoor, en komt zo bij de [1.5 Zijspoorherziening](../processen/1.5%20Zijspoorherziening.md) weer langs.

## Artefacten en processen onder de controlevragen

| Artefact of proces | Rol |
|---|---|
| [3.5 Poortdocument MVP](../artefacten/3.5%20Poortdocument%20MVP.md) | Het poortdocument van deze poort, met de drie antwoorden en het besluit |
| [3.6 Gebruikstoets](../processen/3.6%20Gebruikstoets.md) | De manier om controlevraag 1 Gebruiker te beantwoorden |
| [3.8 Reporeview](../processen/3.8%20Reporeview.md), [3.2 Leerkaart](../artefacten/3.2%20Leerkaart.md), [3.3 Beslisdocumenten](../artefacten/3.3%20Beslisdocumenten.md) | De manier om controlevraag 2 Fundament te beantwoorden |
| [3.4 Dataflowkaart](../artefacten/3.4%20Dataflowkaart.md), [3.7 Privacyreview](../processen/3.7%20Privacyreview.md) | De manier om controlevraag 3 Data te beantwoorden |
| [2.2 Testkaart](../artefacten/2.2%20Testkaart.md) | Optioneel. De testkaart wordt in Verkenning ingevuld; de uitkomst van de toets komt in het poortdocument |

## Poortwachter

De poortwachter MVP.

## Wat in deze uitwerking een voorstel is

- De drie woorden gebruiker, fundament en data, en de formulering van de drie vragen.
- De koppeling van de controlevragen aan de demo. In het gesprek van 18 november kwam de demo als ritueel aan bod, maar de koppeling is niet besproken.
- Het onderbrengen van prognose en waarde bij het besluit in plaats van bij de controlevragen.
- De nieuwe vorm van het 3.5 Poortdocument MVP, met acht velden in plaats van tien.
- De sectie Stoppen en stopsignalen, de toevoeging "werkte het" aan controlevraag 2 Fundament, en de termijn en herinnering voordat stilte als nee telt. Deze drie komen uit het reviewgesprek van 2 december en zijn nog niet met het team besproken.

## Open punten

- Wie een project mag stoppen, en of dat tot nu toe is voorgekomen.
- De aantallen en termijnen bij de stopsignalen. In het team wordt verschillend gedacht over breder, dieper of vernieuwender werken; dat bepaalt mee hoe snel een project stopt.
- Of de stopsignalen ook voor Beta gelden.
- Wat er na de uitkomst terug gebeurt, is bij deze poort niet beschreven.
- Een product kan bij de ene instelling verder zijn dan bij de andere. De metrolijn beschrijft nu één plek op de lijn per project.
- Controlevraag 2 Fundament en controlevraag 3 Data gaan ervan uit dat het antwoord in de repository te vinden is. Dat is nog niet bij een echte repository getoetst.
- Controlevraag 1 Gebruiker ligt buiten de repository en vraagt iemand die het gesprek met de instelling voert. Wie dat doet, is nog niet vastgelegd.
- Wie de poort bewaakt als het mandaat per project ergens anders ligt.
- Wat "businesscase" minimaal moet zijn.
