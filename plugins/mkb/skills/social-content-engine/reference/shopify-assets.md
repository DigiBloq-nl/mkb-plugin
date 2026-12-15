> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Shopify-productgegevens in content

Is Shopify gekoppeld, dan stromen productfoto's, titels, omschrijvingen en
prijzen direct in ontwerpvelden en bijschriften. Dat haalt de twee stappen weg
waarop ondernemers afhaken: een foto zoeken, en een prijs overtypen die ze dan
verkeerd hebben.

---

## Wat je ophaalt

Lees producten en hun varianten. De velden die tellen:

| Shopify-veld | Gebruikt voor |
|---|---|
| `title` | Kopvak, onderwerp van het bijschrift |
| `body_html` | Bron voor de voordeelregel; haal de tags weg, plak nooit kale HTML |
| `images[].src` | Beeldvakken in het ontwerp |
| `variants[].price` | Prijs in het bijschrift of een prijsvak |
| `variants[].compare_at_price` | Enige bron voor een bewering "van / voor" |
| `variants[].inventory_quantity` | Of je het überhaupt uitlicht |
| `tags`, `product_type` | Producten groeperen in een thema |

---

## Van product naar bericht

1. **Kies producten die het posten waard zijn.** Sla alles over wat niet op
   voorraad is of waarvan de voorraad te klein is om een geslaagd bericht te
   overleven. Een uitverkocht product dat op dinsdag wordt uitgelicht, is op
   woensdag een klacht.
2. **Krijg de afbeelding in Canva.** Upload vanaf de afbeeldings-URL van Shopify,
   vraag de uploadjob op tot hij geslaagd is en leg het teruggegeven asset-ID
   vast. Dat ID is de enige waarde die een beeldveld bij automatisch invullen accepteert.
3. **Schrijf de voordeelregel vanuit de omschrijving, niet met de omschrijving.**
   Productomschrijvingen zijn geschreven voor een productpagina, niet voor een
   tijdlijn. Haal het ene concrete punt eruit en laat de rest weg.
4. **Neem de prijs ongewijzigd over.** Kopieer het getal uit het API-antwoord.
   Rond het niet af, reken het niet om en leid geen actieprijs af. Toon het in
   Nederlandse notatie (`€ 1.234,56`) zonder de waarde te veranderen, en zeg
   tegen consumenten de prijs inclusief btw zoals de winkel hem toont.

---

## Regels voor prijzen en beweringen

Een verkeerde prijs in een openbaar bericht is de duurste fout die deze skill
kan maken. De ondernemer kan hem niet stilletjes herstellen nadat honderd mensen
hem gezien hebben.

- Noem alleen een prijs die de koppeling echt teruggaf.
- Zeg alleen "van X, nu Y" als `compare_at_price` bestaat en hoger is dan
  `price`. Bereken nooit een kortingspercentage dat Shopify niet aangaf. Let
  op: voor kortingsaanduidingen gelden in Nederland regels over welke prijs als
  "van"-prijs mag gelden (in het algemeen de laagste prijs in een periode vóór
  de korting) [te controleren]; laat de ondernemer bevestigen dat de "van"-prijs
  daaraan voldoet.
- Schrijf nooit "beperkte voorraad" of "bijna op" tenzij het voorraadaantal dat ondersteunt.
- Ontbreekt een prijs, zeg dat dan en vraag het. Val niet terug op de laatste
  prijs uit een eerdere sessie: prijzen veranderen en de planning leeft lang.

---

## Meerdere producten in één ontwerp

Productrasters en carrousels hebben één beeldvak per product. Noem ze afzonderlijk
en koppel elk aan een specifiek product voordat je ontwerpt:

```
Vak Product1_Image → "Split-airco 5 kW"       → asset_id bevestigd
Vak Product2_Image → "Slimme thermostaat"     → asset_id bevestigd
Vak Product3_Image → (niets)                  → ONTBREEKT, vraag de ondernemer
```

Vul nooit een vak met een herhaalde foto zonder het te vragen. Drie gelijke
tegels in een raster "drie producten" leest als een vergissing, omdat het er een is.

---

## Zonder Shopify

De uitweg is de fotomap van de ondernemer plus wat er in de briefing staat. Het is
een volledige route; het kost alleen een upload en een getypte prijs, en die prijs
moet dan hardop bevestigd worden voordat er iets gepubliceerd wordt.
