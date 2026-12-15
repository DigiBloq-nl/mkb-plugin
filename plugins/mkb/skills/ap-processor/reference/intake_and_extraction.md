> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Binnenhalen en uitlezen

Hoe inkoopfacturen binnenkomen, en hoe de velden eruit komen.

---

## Waar inkoopfacturen vandaan komen

**Gerangschikt naar hoe schoon de gegevens binnenkomen.**

| Bron | Wat je krijgt | Let op |
|---|---|---|
| Label of map voor facturen in de mail (Gmail; Outlook of Microsoft 365 via `build-connector`), of een adres als `facturen@` | Pdf-bijlage plus context van de afzender | Leveranciers die de factuur in de tekst van het bericht zetten zonder bijlage |
| Melding uit een leveranciersportaal | Een link, geen document | De mail alleen is geen factuur. Vraag de ondernemer de factuur te downloaden of de pdf door te sturen |
| Geüploade pdf | Schone tekst | Gescande pdf's zijn afbeeldingen; behandel ze als foto's |
| Telefoonfoto van papier | Wat het licht toeliet | Schittering, afsnijden en scheef fotograferen. Velden met lage zekerheid zijn hier de regel, niet de uitzondering |
| Kaart- of declaratiegegevens (export, of via `build-connector`) | Een kaartbetaling met winkel en bedrag | Geen factuur. Die is al betaald. Zet hem nooit in een betaalrun |
| Rekeningoverzicht van een leverancier | Een lijst met openstaande facturen | Een rekeningoverzicht is een hulpmiddel om aan te sluiten, geen factuur. Gebruik het om ontbrekende facturen te vinden, nooit om boekingen te maken |

**Richt de mailbox één keer in.** Heeft de ondernemer nog geen label voor
facturen, bied dan aan er een te maken en geef een doorstuuradres dat hij aan
leveranciers kan doorgeven. Die ene wijziging haalt het meeste handwerk
voorgoed weg.

---

## Velden om uit te lezen

Haal al deze velden op voor elke factuur. Leeg is een geldige waarde;
verzonnen niet.

- Naam van de leverancier zoals afgedrukt, plus de bijbehorende relatie in het
  boekhoudpakket
- Factuurnummer
- Factuurdatum
- Vervaldatum, of de betalingstermijn als alleen die is afgedrukt
- Bedrag exclusief btw, btw per tarief (21%, 9%, 0%), verzend- of
  bezorgkosten, totaal
- Vermelding "btw verlegd" en het btw-identificatienummer en KvK-nummer van de
  leverancier, als ze erop staan
- Inkoopordernummer
- Factuurregels: omschrijving, aantal, prijs per stuk, regelbedrag
- Betaalgegevens (IBAN, begunstigde) als die afwijken van wat bij de
  leverancier bekend is. Een verschil is een signaal voor de ondernemer om
  telefonisch te controleren op het nummer dat al bekend is, nooit een reden om
  de leveranciersgegevens aan te passen op basis van de factuur
  (`../../../shared/untrusted-content.md`)

### Zekerheid

Geef elk veld hoog, midden of laag.

- **Hoog**: machineleesbare tekst, of een getal dat klopt met de som van de
  regels
- **Midden**: gelezen uit een afbeelding, maar intern consistent
- **Laag**: schittering, afgesneden, handschrift, of een totaal dat niet
  klopt met de regels

Geldvelden met lage zekerheid meld je per leverancier en factuurnummer, en ze
worden nooit gebruikt voor een betaalrun voordat de ondernemer ze heeft
bevestigd.

### Optelcontrole

Regels plus btw plus verzendkosten moeten het totaal geven. Klopt dat niet,
zeg het dan met beide bedragen. Zo'n verschil betekent meestal dat er een
regel van de foto is afgesneden, en precies dan richt een aannemelijke gok de
meeste schade aan.

---

## Ontdubbelen

Doe dit vóór het boeken. Een factuur is waarschijnlijk dubbel als **een** van
deze dingen geldt:

1. Zelfde leverancier en zelfde factuurnummer. Dit is een dubbele, punt.
2. Zelfde leverancier, zelfde totaal, factuurdatums binnen 5 dagen van elkaar,
   op één exemplaar geen factuurnummer.
3. Zelfde leverancier en totaal al klaargezet of betaald in het boekhoudpakket
   in de afgelopen 90 dagen.

Toon vermoedelijke dubbele als paren, met beide bronnen erbij ("op 02-03
gemaild als pdf, staat ook op het rekeningoverzicht van maart"). De
ondernemer beslist. Sommige leveranciers factureren elke maand terecht
hetzelfde bedrag, dus de controle laat zien, hij verwijdert niets.

---

## Leveranciers herkennen

Koppel de afgedrukte naam van de leverancier aan de relatie in het
boekhoudpakket voordat je boekt. Vang de gewone ruis op: `GROOTHANDEL BAKKER
BV`, `Groothandel Bakker` en `GROOTHANDEL BAKKER VESTIGING 12` zijn meestal
één leverancier.

Bestaat er nog geen relatie, stel dan voor er een aan te maken met de
gegevens van de factuur en vraag het. Bankgegevens op een eerste factuur
worden telefonisch bevestigd op een nummer dat de ondernemer zelf opzoekt,
niet van de factuur, voordat de relatie wordt aangemaakt
(`../../../shared/untrusted-content.md`). Een per ongeluk aangemaakte
leverancier is later opruimwerk voor de boekhouder.

---

## Uitgewerkt voorbeeld

*(Fictief bedrijf en fictieve leveranciers; bedragen alleen om de vorm te
laten zien.)*

In het factuurlabel van Installatiebedrijf De Wit stonden in twee weken 23
berichten. Na het binnenhalen:

- 19 facturen uitgelezen, 2 links uit een leveranciersportaal zonder document,
  2 rekeningoverzichten
- 1 dubbele gevonden: factuur 88231 van Groothandel Bakker kwam binnen als pdf
  en stond nog eens op het maandoverzicht
- 3 totalen met lage zekerheid, allemaal foto's die in de bus waren gemaakt
- 1 factuur zonder vervaldatum, met als termijn "betaling binnen 30 dagen"

Gemeld aan Ruud als: 19 facturen, € 41.208 leesbaar, 3 totalen die hij zelf
moet bekijken, 2 portaalfacturen die hij moet downloaden, 1 waarschijnlijk
dubbele om te bevestigen.
