> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Gegevens ophalen per koppeling

Hoe je per koppeling de juiste gegevens ophaalt. Boekhoudpakketten zijn gelijkwaardig
(`../../../shared/connector-neutrality.md`): gebruik wat er gekoppeld is. Beide paden zijn
Nederlands; de landcontrole in stap 0 van de skill gaat voor alles hieronder.

---

## Elk boekhoudpakket: wat je nodig hebt

| Gegeven | Waarvoor |
|---|---|
| Winst-en-verliesrekening over het boekjaar | Winst of resultaat volgens de administratie |
| Balans per einde boekjaar | De afsluitposten |
| Grootboekmutaties van de btw-rekeningen | De aansluiting van de btw over het jaar |
| Grootboekmutaties privé of rekening-courant dga | Onttrekkingen, stortingen, mutaties |
| Activastaat of de rekeningen vaste activa | Investeringen en afschrijvingen |
| Inkoopfacturen of betalingen per relatie over het jaar | Het overzicht betalingen aan derden |
| Relatiegegevens met KvK- en btw-nummer | De status per relatie in onderdeel C |

Lees het boekjaar uit de gegevens van de administratie voordat je periodes kiest. Is het boekjaar
niet het kalenderjaar, zeg dan op welke basis het overzicht is gemaakt.

Totalen tel je na uit de regels, niet uit een samenvattingsveld
(`../../../shared/boekhoudpakket-valkuilen.md`).

---

## Digibloq en Moneybird

Gebruik wat de toollijst van de gekoppelde server biedt. Veldnamen staan in de toolbeschrijving;
neem ze daaruit over en raad ze niet. Er zijn voor deze pakketten nog geen valkuilen in
aanroepvorm vastgesteld (`../../../shared/connector-call-shapes.md`), dus controleer totalen
extra door de regels na te tellen. Geeft de koppeling een gegeven uit de tabel hierboven niet,
vraag dan om een export daarvan.

---

## Xero

- **Jaarcijfers:** `get_profit_and_loss` over het boekjaar. Lees eerst
  `get_organisation_info` als de bedrijfscontext geen Country of Currency heeft: die geeft
  beide, plus de basisvaluta. `get_organisation_financial_year` geeft het einde van het
  boekjaar; resolveer de data één keer en zeg op welke basis het overzicht is.
- **Betalingen aan derden:** `get_bills` met `include_line_items=true`, status `PAID`,
  gegroepeerd op `contact.name`. **Wijs elke inkoopfactuur toe aan het jaar waarin hij is
  betaald als het overzicht over betalingen gaat**, en zeg dat erbij: een factuur van december
  die in januari is betaald, valt dan in het volgende jaar. Haal facturen uit beide jaren rond
  de jaargrens op. Laat facturen voor goederen, terugbetalingen en overboekingen weg.
- Per contact: naam, belastingnummer aanwezig of niet, totaal betaald, betaaldata.

**Bevestig elke toolnaam in dit onderdeel voor de eerste echte run.**

---

## Zoho Books

Geen rapportendpoints, dus beide paden worden uit documentlijsten samengesteld, en dat staat
erbij.

- **Jaarcijfers.** `list_invoices` over het boekjaar met `response_option=3` (opgeteld
  `total`), en `list_expenses` over dezelfde periode, opgeteld op `total`. Omzet min kosten
  is het resultaat voor het overzicht: **een gefactureerd-en-geboekt resultaat, geen
  winst-en-verliesrekening.** Zeg dat in de uitvoer; de accountant bevestigt de basis.
  `get_organization` geeft `country_code`, `currency_code` en `fiscal_year_start_month`
  voor de landcontrole en het boekjaar.
- **Betalingen aan derden.** `list_contacts` met `contact_type=vendor`, met de aanwezigheid
  van een belastingnummer als statussignaal. Daarna `list_expenses` per `vendor_id` over het
  boekjaar, opgeteld op `total` per betaaljaar.
- **Wat het niet kan:** er is geen object voor inkoopfacturen en geen lijst van betalingen aan
  leveranciers, dus alleen kosten tellen mee. Een leverancier die via inkoopfacturen is betaald,
  is hier onzichtbaar. Zeg dat, en vraag om de export van betalingen per leverancier uit de
  rapporten als het bedrijf inkoopfacturen gebruikt.

---

## E-Boekhouden en Exact Online

Geen eigen koppeling in deze plugin: via `build-connector` of een export. Vraag om de
winst-en-verliesrekening, de balans, de grootboekmutaties van de btw- en privérekeningen en een
overzicht van betalingen per relatie over het boekjaar, als CSV of Excel. Daarna gelden dezelfde
controles als voor elk ander pakket.

---

## PayPal: betalingen aan derden

Haal alle **verstuurde zakelijke betalingen** over het boekjaar op (niet ontvangen).

Velden:
- Naam of e-mailadres van de ontvanger
- Totaal per ontvanger over het jaar
- Soort transactie
- Datum

**Laat weg:** persoonlijke betalingen, terugbetalingen, geschillen en overboekingen naar eigen
rekeningen. Een e-mailadres van een privépersoon komt niet in het overzicht; gebruik de naam.

---

## Stripe: betalingen aan derden

Haal alle **overboekingen naar externe rekeningen** op (betalingen aan opdrachtnemers, niet
uitbetalingen naar de eigen bankrekening van het bedrijf).

Velden:
- Naam of id van de ontvanger
- Totaal per ontvanger over het jaar
- Omschrijving of metadata (om te bevestigen dat het om diensten gaat)

**Laat weg:** uitbetalingen naar de eigen bankrekening van het bedrijf.

Gebruik PayPal en Stripe ook om te controleren of de omzet uit die platforms in de administratie
staat. Let op: platforms tonen bedragen inclusief btw.

---

## Terugval met exports

Is een koppeling niet beschikbaar, vraag de ondernemer om:
1. Een export van de winst-en-verliesrekening, de balans en de grootboekmutaties uit zijn
   boekhoudpakket (CSV of Excel)
2. Een export van de transacties uit PayPal
3. Een export van de uitbetalingen en overboekingen uit Stripe
4. Een export van de bankmutaties over het jaar als die niet in het pakket staan

Kolommen om naar te zoeken in een geüploade CSV (namen verschillen per export):
- Winst-en-verliesrekening: omschrijving, rekening, bedrag, soort (opbrengst of kosten)
- Bank, PayPal en Stripe: naam tegenpartij, bedrag, datum, omschrijving

Let op de Nederlandse getalnotatie (komma voor decimalen). Kloppen de kolommen niet, vraag de
ondernemer welke kolom de naam en welke het bedrag is.
