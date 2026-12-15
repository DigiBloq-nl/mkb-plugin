> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Gegevensbronnen

Waar verkoop en voorraad vandaan komen, en wat er in de gegevens moet zitten voordat de berekening te vertrouwen is.

---

## Verplichte velden

Alles daarna hangt hiervan af. Wat ontbreekt, vraag je één keer en onthoud je.

| Veld | Nodig voor | Als het ontbreekt |
|---|---|---|
| Artikelnummer (SKU) of artikel-ID | Alles | Voor dat artikel kun je niet verder |
| Artikelnaam | Een leesbaar overzicht | Gebruik het artikelnummer en zeg dat de naam ontbreekt |
| Verkochte stuks, per datum | Snelheid | Geen snelheid, geen datum waarop het op is. Meld het artikel |
| Voorraad | Dagen voorraad | Meld het; snelheid alleen zegt niet wanneer het op is |
| Datum van de telling | De juistheid van alles | Vraag het. Een oude telling is hier de vaakste stille fout |
| Inkoopprijs (excl. btw) | Bedragen op de inkooplijst | Meld voor dat artikel alleen stuks en zeg waarom |
| Verkoopprijs | Geld in te veel voorraad, en marge | Optioneel, wel nuttig |
| Leverancier | Inkooporder maken | Groepeer als "leverancier onbekend" en vraag het |
| Levertijd | Of er nog tijd is om te bestellen | Vraag het één keer per leverancier en onthoud het |
| Stuks in bestelling | Niet dubbel bestellen | Vraag het. Dit is het najagen waard: het leidt echt tot te veel inkopen |
| Verpakkingseenheid of minimale bestelhoeveelheid | Realistische aantallen | Rond af op hele stuks en zeg dat het niet is toegepast |

---

## Shopify

De voorkeursbron. Haal op:

- Bestellingen met regels over de terugkijkperiode, minstens 90 dagen, 400 dagen als seizoensinvloed meetelt
- Voorraadniveaus per variant per locatie (`get-inventory-levels` neemt één `productId` per aanroep; loop over de producten die de ronde nodig heeft, `../../../shared/connector-call-shapes.md`)
- Product- en variantgegevens voor inkoopprijs, verkoopprijs en leverancier

Let op:

- **Voorraad op meerdere locaties.** Tel alleen op over locaties als de ondernemer uit één voorraad verkoopt. Anders raken artikelen per locatie op en verbergt een totaal dat.
- **Varianten.** Snelheid hoort bij de variant. Een shirt dat goed verkoopt in M en nooit in XL, ziet er op productniveau gezond uit.
- **Geannuleerde en terugbetaalde bestellingen.** Tel ze niet mee als verkocht.
- **Bundels en sets.** Een verkochte bundel verbruikt voorraad van de onderdelen. Gebruikt de winkel bundels, vraag dan hoe de onderdelen worden bijgehouden voordat je de getallen vertrouwt.

## Andere kassa- en voorraadsystemen

Kassasystemen (zoals Lightspeed of Square) en ERP- of boekhoudpakketten met voorraad (zoals Exact Online of NetSuite) staan niet als koppeling in de plugin. Ze lopen via `build-connector` of via een export die de ondernemer aanlevert; behandel die export als de CSV-route hieronder.

Twee dingen om op te letten, wat het systeem ook is:

- **Voorraadbeheer staat vaak maar voor een deel aan.** Controleer welke artikelen echt een telling hebben voordat je een nul als nul behandelt.
- **Bestelpunten die er al in staan zijn context, geen waarheid.** Ze zijn vaak jaren oud, en laten zien waar de berekende waarde afwijkt van de opgeslagen waarde is echt nuttig.

---

## De CSV-route

Een volwaardige stand. Twee bestanden of één.

**Bestand met verkoopgeschiedenis**, één regel per verkoop of per artikel per dag:

```
sku, date, units_sold
```

**Voorraadbestand:**

```
sku, name, on_hand, unit_cost, vendor, lead_time_days, on_order
```

Accepteer de kolomnamen die uit hun systeem komen en koppel ze. Meld de koppeling terug, zodat de ondernemer een verkeerde gok ziet voordat het een inkooporder wordt. Let op Nederlandse notatie in exports: een komma als decimaalteken en een punt als duizendtalscheiding (`1.234,56`).

**Vraag naar de datum van de telling.** Die staat bijna nooit in het bestand, en is het verschil tussen een juiste datum waarop het op is en een die twee weken te laat is.

---

## Controles op de gegevens vóór de berekening

Voer deze uit en meld wat ze vinden:

1. **Negatieve voorraad.** Komt in de meeste systemen voor, en betekent dat de telling niet klopt. Meld het.
2. **Artikelen met verkoop maar zonder voorraadregel**, of met voorraad maar zonder verkoop.
3. **Dubbele artikelnummers** met verschillende namen.
4. **Een geschiedenis korter dan 28 dagen**: zeg dat; de 28-dagensnelheid is dan niet betrouwbaar.
5. **Periodes zonder verkoop** die samenvallen met nul voorraad. Dat zijn periodes waarin het op was, geen vraag. Zie `velocity_and_reorder.md`.

---

## Uitgewerkt voorbeeld (verzonnen)

Installatiebedrijf Okkerse heeft gangbare onderdelen in de bussen en in de werkplaats. Geen Shopify: Ruud exporteerde twee CSV's uit het portaal van zijn groothandel en telde op een zaterdag het werkplaatsschap.

- 84 artikelen, 120 dagen verbruiksgeschiedenis
- Voorraad geteld op 15-03, bevestigd met Ruud
- Levertijden ontbraken voor allemaal; Ruud gaf er twee per leverancier: Groothandel Van Dijk 3 dagen, Groothandel De Vries 10 dagen
- 6 artikelen hadden verbruik maar geen voorraadregel: onderdelen die direct naar klussen gingen en nooit op het schap stonden. Uitgesloten en gemeld
- 2 negatieve tellingen gemeld, beide compressoren, beide opnieuw geteld
