> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Seizoensinvloed

Wanneer je aanpast voor het seizoen, wanneer je het vraagt, en hoe je zegt welke van de twee je deed. Namen en getallen in de voorbeelden zijn verzonnen; bedragen exclusief btw.

---

## De drempel

**Pas alleen aan met minstens 400 dagen geschiedenis.** Dat geeft een heel jaar plus genoeg overlap om dezelfde weken van jaar op jaar te vergelijken.

Met minder bereken je geen factor. Vraag het de ondernemer.

De reden is simpel: een seizoensfactor uit negen maanden gegevens is rekenwerk op een aanname. Het komt eruit als een echt getal ("1,6x voor juni") en het wordt gebruikt om echte voorraad te kopen. De ondernemer kent het eigen seizoen al beter dan dat getal, en vragen kost één regel.

---

## Met een jaar of meer

Vergelijk de komende planperiode met dezelfde kalenderperiode vorig jaar, per artikel of per categorie.

```
seasonal_factor = units_sold(same window, last year) ÷ units_sold(trailing 28d, last year)
```

Pas de factor toe op de bestelsnelheid (de 28-dagensnelheid), en op de snelheid voor de datum waarop het op is als je het seizoen in vooruitkijkt. Begrens hem: alles boven 3x of onder 0,3x laat je de ondernemer zien in plaats van het stil toe te passen, omdat zulke uitersten meestal wijzen op een actie, een periode zonder voorraad of een eenmalige gebeurtenis in de gegevens van vorig jaar, niet op een echt seizoen.

Gebruik bij voorkeur **factoren per categorie** voor artikelen met dunne eigen geschiedenis. De cijfers van één artikel van een jaar geleden zijn grillig; die van de categorie niet.

**Kijk of het artikel in de vergelijkingsperiode van vorig jaar op was.** Was het vorig jaar in juni niet op voorraad, dan geven de stuks van vorig jaar juni een te lage vraag aan, en een factor daaruit bestelt dit jaar in juni te weinig. Zeg dat in plaats van hem toe te passen.

---

## Zonder een jaar

Zeg wat je hebt en stel één vraag:

> Ik heb 120 dagen geschiedenis, dus ik kan je seizoen niet in de gegevens zien. Je gaat de zomer in: lopen filters en condensatoren dan anders bij je? Geef me een ruwe factor en ik bereken de bestelling daarop. Anders plan ik op de huidige snelheid en sturen we bij als het verandert.

Gebruik dan wat de ondernemer zegt en **zet op de inkooplijst waar het getal vandaan komt**:

> Berekend op 1,8x de huidige snelheid volgens jouw inschatting, niet uit de geschiedenis.

Dat label laat de ondernemer het volgend kwartaal bijstellen. Zes weken later is een aangepast getal zonder label niet te onderscheiden van een berekend getal.

---

## Als de ondernemer een einde aan het seizoen noemt

Een seizoen heeft twee data, en de tweede doet de schade. 60 dagen voorraad bestellen op de drukke snelheid, zes weken voordat de drukke periode afloopt, koopt een maand voorraad voor een maand die niet komt, en die blijft tot volgend jaar op het schap staan tegen de oude prijs.

**Noemt de ondernemer een einddatum, begrens de bestelling dan op de dagen die er in het seizoen over zijn.** Begrens niet stilletjes:

```
days_left       = season_end_date − expected_arrival_date
target_uncapped = (60 + lead_time_days) × sizing_velocity
target_capped   = days_left × sizing_velocity
```

Laat beide getallen zien en zeg welke wordt besteld:

> Ruud zegt dat het aircoseizoen eind augustus afloopt: 47 dagen nadat deze
> bestelling binnenkomt, niet 60. Bij 7,0 per dag met 20 op voorraad is dat 309
> stuks, dus 8 dozen: € 1.184. Zonder begrenzing waren het 11 dozen voor € 1.628
> geweest; de drie extra dozen hadden tot volgend jaar mei op het schap gestaan.

De ondernemer kan dit altijd overrulen. Sommige artikelen zijn het waard om mee te nemen naar volgend jaar: een filter blijft goed en de prijs gaat alleen omhoog. Andere niet, en een langzame staart het rustige seizoen in is precies waar het geld vast komt te zitten. **De keuze van de ondernemer, met beide getallen op tafel.**

Een paar dagen staart na de einddatum is prima als de ondernemer erom vraagt; zeg de zin, voeg het niet stilletjes toe.

Eindigt het seizoen voordat de voorraad überhaupt binnen kan zijn, bestel dan niet. Zeg dat gewoon en zet het artikel op de volglijst voor volgend seizoen, met de beslisdatum er al op.

---

## Aanpassingen voor bekende gebeurtenissen

Seizoen is niet alleen de kalender. Vraag ernaar en leg vast:

- Een grote klus, opdracht of evenement dat voorraad gaat opsouperen
- Een geplande actie of uitverkoop
- Een aangekondigde prijsverhoging van een leverancier, wat soms vroeg inkopen rechtvaardigt
- Een sluiting bij de leverancier: veel leveranciers zijn een periode dicht (in de bouw en installatie vaak tijdens de bouwvak, en rond de feestdagen), en rond die periode verdubbelen levertijden. Vraag de data aan de ondernemer of leverancier; neem ze niet aan

Dit zijn eenmalige aanpassingen, toegepast op bepaalde artikelen, en altijd gelabeld als aangeleverd door de ondernemer in plaats van berekend.

---

## De aanpassing melden

Elke regel met seizoensaanpassing laat beide getallen zien:

```
Compressor, 10 kW                SKU CMP-10
  Huidige snelheid   0,4 per dag (28d)
  Seizoen            1,9x: juni liep vorig jaar 1,9x het voorjaarstempo
  Berekend op        0,76 per dag
  Voorraad           11 stuks, 14 dagen voorraad op het seizoenstempo
  Status             NU BESTELLEN
```

De niet-aangepaste snelheid naast de aangepaste laten zien, maakt de aanpassing controleerbaar. Vindt de ondernemer 1,9x te hoog, dan kan die dat zeggen voordat de inkooporder weggaat.

---

## Uitgewerkt voorbeeld

De werkplaats van Ruud, plannen richting juni.

- Maar 120 dagen geschiedenis. Geen berekende factoren.
- Ruud direct gevraagd. Zijn antwoord: "Filters en condensatoren gaan los in de eerste warme week. Compressoren misschien het dubbele. De rest blijft gelijk."
- 2,0x toegepast op filters, condensatoren en compressoren, op de inschatting van Ruud. De rest gepland op de huidige 28-dagensnelheid.
- Inkooplijst gelabeld: drie categorieën berekend op Ruuds seizoensinschatting, de rest op de recente snelheid.
- Genoteerd voor volgend jaar: met een heel jaar geschiedenis kunnen deze factoren volgend voorjaar worden berekend en vergeleken met wat hij inschatte.
