---
name: report-pack
description: Levert het vaste rapportpakket van de ondernemer op een vast ritme. Draait de opgeslagen rapportdefinitie uit report-builder, zet er een business-pulse-momentopname omheen zodat de cijfers context hebben, en levert één samenvatting in de chat plus de werkmap. Eén keer vastgelegd, daarna op schema geleverd zonder dat erom gevraagd hoeft te worden. Werkt met elke afzonderlijke gekoppelde bron, of helemaal vanuit een geüploade CSV of XLSX. Gebruik het als de ondernemer vraagt om zijn rapportpakket of zijn cijfers van de week of de maand, of zegt "stuur me het gebruikelijke rapport", "draai mijn rapportpakket", "zet dit elke maandag klaar" of "ik wil deze cijfers vast op een schema".
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Rapportpakket

Koppel twee skills zodat de vaste cijfers van de ondernemer vanzelf binnenkomen, met genoeg context om erop te handelen: `report-builder` voor het pakket zelf, `business-pulse` voor het beeld eromheen.

Ondernemers hebben het rapport dat ze willen al in hun hoofd. Wat ze niet hebben, is dat het er maandag gewoon ligt zonder dat ze erachteraan moeten. Dat is hier het hele werk.

## Stap 1: Het rapportpakket (report-builder)

Roep `report-builder` aan. Die is eigenaar van de specificatie, het ophalen van de gegevens, de berekeningen en de werkmap; bouw daar hier niets van na.

- **Gaat erin:** de beschrijving van het pakket door de ondernemer, of de naam van een opgeslagen pakket.
- **Komt eruit:** een samenvatting in de chat, een XLSX-werkmap en een opgeslagen definitie.

`report-builder` kijkt eerst in zijn opgeslagen definities. Bestaat het pakket al, dan draait het opnieuw zonder de ondernemer opnieuw te ondervragen. Bestaat het niet, dan stelt het de specificatie op en laat het die één keer bevestigen.

**Goedkeuringsmoment: de specificatie bevestigen.** Een nieuw pakket krijgt één bevestiging van de ondernemer voordat het draait. Een pakket met een opgeslagen definitie niet. Iemand vragen een rapport te beschrijven dat hij vorige maand al heeft vastgelegd, is de snelste manier om deze opdracht kapot te laten voelen.

## Stap 2: De momentopname voor context (business-pulse)

Roep na het pakket `business-pulse` aan voor dezelfde periode.

- **Gaat erin:** de periode die het pakket besloeg.
- **Komt eruit:** geld, omzettrend, pijplijn, aandachtspunten en het ene ding dat aandacht nodig heeft.

De momentopname is context, geen tweede rapport. Ze beantwoordt de vraag die het pakket altijd oproept: de cijfers zijn veranderd, maar gaat het goed met het bedrijf?

**Hier geen goedkeuringsmoment.** Beide stappen lezen alleen. Er wordt niets verstuurd, gepubliceerd of geboekt, dus er is tussendoor niets voor de ondernemer om goed te keuren.

## Stap 3: Lever het als één geheel

Eén bericht, in deze volgorde: de samenvatting van het pakket, dan de momentopname in twee of drie regels, dan de werkmap.

Ruud van Dijk van Installatiebedrijf Van Dijk (fictief) krijgt zijn maandagpakket: omzet per ploeg tegenover vorig jaar, ouderdomsanalyse debiteuren, loonkosten als percentage van de omzet. Daaronder: € 61.400 op de bank, twee facturen ouder dan 60 dagen, één bus staat nog stil. Hij leest beide in anderhalve minuut en weet wat zijn maandag is.

Lever nooit twee losse stukken. Een pakket en een momentopname die apart binnenkomen zijn twee dingen om te lezen; samen zijn ze één briefing.

Maak van die briefing één HTML-pagina in de huisstijl (`../../shared/artifact-style.md`), als aanvulling op de samenvatting in de chat en de werkmap, nooit in plaats ervan. De kerncijfers van het pakket zijn stat-tegels met hun vergelijking als contextregel; de gegroepeerde rijen staan in een tabel met tabular-nums; de context van de momentopname staat in een eigen vak eronder, met statuslabels (waarschuwing of kritiek) bij de aandachtspunten; bronnen die niet bereikbaar waren staan in één rustige regel onderaan.

## Stap 4: Leg het ritme één keer vast

**Bied het schema één keer aan, na een run waar de ondernemer iets aan had.** Niet eerder: een ritme aanbieden voor een pakket dat nog niemand heeft gezien, is een abonnement verkopen.

Vraag het gewoon: "Wil je dit elke maandagochtend?" Bij een ja sla je het ritme op bij de rapportdefinitie in `report-builder` en bevestig je in één regel: "Opgeslagen. Dit draait elke maandagochtend."

Houd je daar dan aan. Elke geplande run herhaalt stap 1 tot en met 3 zonder vragen, zonder opnieuw te bevestigen en zonder het ritme opnieuw aan te bieden. Een gepland rapport dat de ondernemer iets vraagt, is geen gepland rapport meer.

Bij een nee, of bij geen antwoord, laat je het los en vraag je het nooit meer.

Alleen bij een run waar de ondernemer bij is, nooit bij een geplande, sluit je af met één regel over wat er is geleverd, dan de meest relevante volgende stap en hooguit twee andere in de buurt:

- Riep het pakket een vraag over geld op: "kasprognose" draait `cash-flow-snapshot`.
- Meldde de momentopname achterstallige debiteuren: "wie moet mij nog betalen" draait `invoice-chase`.
- Om te veranderen wat het pakket volgt: "maak een rapport" draait `report-builder`.

Hooguit drie aanbiedingen. Herhaal nooit een aanbod dat de ondernemer deze sessie heeft afgewezen.

## Stap 5: Een dunne run afmaken zonder te stoppen

Een geplande run gebeurt ook als niet elke koppeling gezond is. Valt een bron uit, dan zet `report-builder` dat cijfer op "n.v.t." en noemt het de bron; het pakket gaat toch de deur uit.

**Sla een geplande levering nooit over omdat de gegevens onvolledig waren.** Een pakket met één gat en een toelichting is nuttig. Een stille maandag leest alsof de plugin kapot is, en de ondernemer verwacht het daarna niet meer.

Heeft de ondernemer helemaal geen koppelingen, dan is de CSV-route het pakket. Vraag één keer om de export, draai hetzelfde rapport uit het bestand en houd het ritme aan.

## Wat je niet doet

- **Ondervraag de ondernemer niet opnieuw over een opgeslagen pakket.** Kijk elke run eerst naar de opgeslagen definitie.
- **Bouw de rapportlogica hier niet na.** `report-builder` is eigenaar van de specificatie, de berekeningen en de werkmap.
- **Reken de cijfers van de momentopname niet opnieuw uit.** `business-pulse` is er eigenaar van, zodat er één set cijfers is.
- **Bied het ritme niet twee keer aan.** Eén keer, na een nuttige run, daarna nooit meer.
- **Vraag niets bij een geplande run.** Gepland betekent dat het binnenkomt zonder dat de ondernemer erbij hoeft te zijn.
- **Sla geen run over omdat een koppeling faalde.** Lever hem met het gat benoemd.
- **Lever het pakket en de momentopname niet als twee berichten.** Eén briefing, één keer lezen.

## Een pakket gebruiken dat hier niet staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de ondernemer dat deze werkwijze een pakket gebruikt dat niet gekoppeld is of hier niet staat, bied dan `build-connector` aan. Die kijkt eerst in de officiële koppelingenlijst en koppelt anders via Zapier, en bouwt nooit zelf iets tegen een kale API. Is de koppeling er eenmaal, dan hoort het pakket bij deze skill zoals elke andere optionele koppeling, met dezelfde goedkeuringsmomenten.
