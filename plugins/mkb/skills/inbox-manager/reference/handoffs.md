> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Overdrachten

De inbox is waar de meeste gebeurtenissen in een bedrijf als eerste opduiken. Een inkoopfactuur, een nieuwe lead, een afsprakenverzoek en een klacht komen allemaal als mail binnen voordat ze ergens anders bestaan. Daarom is deze skill het startpunt voor de rest van de plugin.

**Elke overdracht krijgt een regel in het overzicht.** Een punt dat zonder vermelding in een andere skill verdwijnt, leest voor de ondernemer als een verloren mail, en één daarvan maakt een week vertrouwen ongedaan.

---

## Wat waarheen gaat

| Wat er binnenkwam | Gaat naar | Wat die skill ermee doet |
|---|---|---|
| Inkoopfactuur, rekeningoverzicht, bonnetje boven de grens van de ondernemer | `ap-processor` | Leest de regels uit, boekt ze voor, zet de boeking klaar en stelt een betaalronde voor met aparte goedkeuring |
| Melding van een webformulier, binnenkomende aanvraag, "doen jullie ook..." van een onbekende | `speed-to-lead` | Kwalificeert, schrijft het snelle antwoord met echte afspraaktijden, en meldt de warme leads aan een mens |
| Afsprakenverzoek, heen-en-weer over de agenda, agenda voor iets wat al gepland is | blijft in deze skill, geen overdracht | Het planningsantwoord wordt hier geschreven, volgens `reply_drafting.md`, met een eventueel agendaconflict erbij |
| Klant die reageert op een te late betaling | `invoice-chase` | Neemt de incassowisseling en de betalingsregeling over |
| Contract, geheimhoudingsovereenkomst, raamovereenkomst of algemene voorwaarden als bijlage | `contract-review` | Wijst afwijkende bepalingen aan en maakt voorgestelde wijzigingen |

Wat nergens past, blijft hier en wordt gewoon ingedeeld.

**Een doorgegeven aanvraag blijft alleen een concept.** `speed-to-lead` verstuurt ook nooit zelf; een antwoord dat in deze inbox begon, wacht net als elk ander concept hier op het ja van de ondernemer. De overdracht verplaatst het kwalificeren, niet de toestemming om te versturen.

**Ook een planningsmail gaat nooit uit handen van de ondernemer.** Deze skill schrijft het antwoord; hij boekt, accepteert of weigert nooit iets. Zeg dat het antwoord klaarstaat en wacht.

---

## Hoe je ze herkent

**Een inkoopfactuur, geen bonnetje.** Een factuur vraagt om geld dat nog niet is betaald: een factuurnummer, een vervaldatum, een openstaand bedrag, betaalinstructies. Een bonnetje bevestigt geld dat al is betaald. Bonnetjes worden afgehandeld en gearchiveerd; facturen gaan naar `ap-processor`. Draai je dat om, dan ligt een factuur in het archief tot hij te laat is.

**Een echte aanvraag, geen verkooppraatje.** Een aanvraag beschrijft het eigen probleem en vraagt of de ondernemer kan helpen. Een verkooppraatje beschrijft het product van de afzender. Verkooppraatjes worden afgehandeld en nooit getoond. Is het echt onduidelijk, behandel het dan als aanvraag: de kosten van één overbodige kwalificatie zijn veel lager dan die van één gemiste klant.

**Een planningsmail, niet een mail waarin een datum staat.** "Kan donderdag om 14:00?" is planning. "We waren donderdag klaar" niet.

---

## Wat je doorgeeft

Geef de hele mailwisseling door, geen samenvatting. De ontvangende skill heeft de bijlage nodig, het adres van de afzender, de hele geschiedenis en de tijden. Een samenvatting verliest de pdf van de factuur, en dat is het enige wat `ap-processor` echt nodig heeft.

**Geef in de plakstand de volledige geplakte tekst door, precies zoals de ondernemer hem gaf**, en zeg gewoon dat de bijlage ontbreekt:

```
Factuur Groothandel Van Dijk → ap-processor. Ik heb alleen de geplakte tekst,
niet de pdf, dus de regels moeten uit de tekst hieronder of uit het bestand zelf komen.
```

Geef ook door wat je al weet, zodat het werk niet dubbel gebeurt:

- In welke groep je het had gezet
- Een deadline of bedrag dat je eruit haalde
- Of iemand van het bedrijf al antwoordde

---

## Als de ontvangende skill niet is geïnstalleerd

Zeg dat met naam en houd het punt vast. Laat het niet vallen en doe niet alsof het is afgehandeld.

```
Er kwamen 2 inkoopfacturen binnen (Groothandel Van Dijk € 1.847, Groothandel De Vries € 612).
ap-processor is niet geïnstalleerd, dus ze staan bij "jij moet hier iets mee", met de
vervaldata erbij.
```

De ondernemer kan dan kiezen of die hem installeert of de facturen met de hand doet. Hoe dan ook gaat er niets verloren, en dat is de belofte van deze skill.

---

## Uitgewerkt voorbeeld: Installatiebedrijf Okkerse (verzonnen)

Het indelen op dinsdag leverde voor Ruud drie overdrachten op:

- **Factuur Groothandel Van Dijk nr. 88214, € 1.847, betalen binnen 30 dagen, vervalt 12-08** → `ap-processor`. Volledige pdf bijgevoegd, nog niets geboekt.
- **Rekeningoverzicht Groothandel De Vries, € 612** → `ap-processor`. Een overzicht, geen factuur, dus gemarkeerd zodat Ruud kan bevestigen dat het klopt met de twee facturen die al betaald zijn.
- **Webformulier, particulier in Tilburg, "airco koelt boven niet"** → `speed-to-lead`. Binnengekomen om 23:40, onbeantwoord, dus qua reactietijd het oudste punt in de wachtrij.

Alle drie stonden in het overzicht onder "doorgegeven", met één regel elk. Ruud weet waar ze heen zijn.
