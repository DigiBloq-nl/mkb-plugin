> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Uitgewerkt voorbeeld: kasprognose

*(Fictieve klanten en bedragen; alleen om de vorm te laten zien.)*

**Situatie:** klein dienstverlenend bedrijf. Moneybird en PayPal gekoppeld.
Drie actieve klanten, maandelijkse lonen, kantoorhuur.

---

## Invoer (uit de koppelingen)

**Ouderdomsanalyse debiteuren (Moneybird):**

| Klant | Factuur | Bedrag | Vervaldatum | Dagen open |
|---|---|---|---|---|
| Bakkerij De Linde | F-112 | € 8.400 | 10-04 | 12 |
| Studio Blauwlucht | F-108 | € 14.200 | 22-04 | 0 |
| Hoveniersbedrijf Kreek | F-115 | € 6.000 | 05-05 | n.v.t. |

**Betaalvertraging uit het verleden (uit de PayPal-uitbetalingen):**

| Klant | Gemiddelde vertraging | Standaardafwijking | Bekende betalingen |
|---|---|---|---|
| Bakkerij De Linde | 18 dagen | 4 dagen | 11 |
| Studio Blauwlucht | 7 dagen | 2 dagen | 8 |
| Hoveniersbedrijf Kreek | 12 dagen | 5 dagen | 6 |

**Vaste lasten (terugkerende inkoopfacturen in Moneybird, lonen uit de
salarisadministratie):**
- Lonen: € 22.000, gaan eraf op 15 april
- Huur: € 3.200, gaat eraf op 1 mei
- Softwareabonnementen: € 480, gaan eraf op 1 mei

---

## Uitkomst stap 3: verschoven ontvangstdatums

| Klant | Factuurbedrag | Verwachte ontvangst | Toelichting |
|---|---|---|---|
| Bakkerij De Linde | € 8.400 | 28-04 | Vervalt 10-04 + 18 dagen gemiddelde vertraging |
| Studio Blauwlucht | € 14.200 | 29-04 | Vervalt 22-04 + 7 dagen gemiddelde vertraging |
| Hoveniersbedrijf Kreek | € 6.000 | 17-05 | Vervalt 05-05 + 12 dagen gemiddelde vertraging |

---

## Uitkomst stap 4: prognose voor 30, 60 en 90 dagen

Berekening van de bandbreedte:
- Gewogen gemiddelde standaardafwijking: 3,6 dagen
- Gewogen gemiddelde vertraging: 12,7 dagen
- band_pct = 3,6 / 12,7 = **28,3%**

| Periode | Verwachte ontvangsten | Verwachte uitgaven | Netto | Laag (−28%) | Hoog (+28%) |
|---|---|---|---|---|---|
| 0 tot 30 dagen | € 22.600 | € 22.000 | +€ 600 | −€ 5.928 | +€ 7.128 |
| 31 tot 60 dagen | € 6.000 | € 3.680 | +€ 2.320 | +€ 1.670 | +€ 2.970 |
| 61 tot 90 dagen | € 0 | € 0 | € 0 | n.v.t. | n.v.t. |

---

## Uitkomst stap 5: gemelde risico's

1. **Krap bij de lonen:** de lonen (€ 22.000) gaan eraf op 15 april. Lage
   schatting van de ontvangsten tot en met 14 april: € 0 (beide ontvangsten
   vallen op 28 en 29 april). Risico op tekort: tot € 22.000.
   *Advies: bevestig vóór 14 april met Bakkerij De Linde en Studio Blauwlucht
   wanneer zij betalen.*

2. **Late betaler:** Bakkerij De Linde betaalt gemiddeld 18 dagen te laat.
   Hun factuur van € 8.400 (vervalt 10-04) schuift naar 28 april, na de
   lonen.

---

## Uitkomst stap 6: samenvatting in de chat

**Kasprognose, 23-04-2026 tot en met 21-07-2026**
Bronnen: Moneybird, PayPal
Beginsaldo: niet bekend, alleen de verandering

| Periode | Verwacht | Laag | Hoog |
|---|---|---|---|
| Netto 30 dagen | +€ 600 | −€ 5.928 | +€ 7.128 |
| Netto 60 dagen | +€ 2.320 | +€ 1.670 | +€ 2.970 |
| Netto 90 dagen | € 0 | n.v.t. | n.v.t. |

Risico's gemeld: 2
- Krap bij de lonen: € 22.000 aan lonen op 15-04; de ontvangsten komen pas
  op 28 en 29 april binnen. Risico op tekort in de lage schatting: tot
  € 22.000.
- Late betaler: Bakkerij De Linde (gemiddeld 18 dagen vertraging) schuift
  € 8.400 voorbij de loondatum.

Bandbreedte: ±28% (op basis van het betaalgedrag van 3 klanten).

Deze prognose is gebaseerd op de debiteuren en crediteuren in Moneybird en de
uitbetalingsgeschiedenis van PayPal. Het is geen financieel of fiscaal advies;
controleer het met je boekhouder of accountant voordat je beslissingen over
financiering neemt.

**XLSX:** `cash-flow-snapshot-2026-04-23.xlsx` met de tabbladen Samenvatting,
Detail en Risico's.
