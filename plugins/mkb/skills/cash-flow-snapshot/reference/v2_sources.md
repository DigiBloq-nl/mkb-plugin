> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Meer bronnen

Extra gegevensbronnen voor hetzelfde prognosemodel. De rekenwijze verandert
niet; deze bronnen vergroten wat het model kan zien.

Haal alles in één keer parallel op. Een prognose die vijf systemen na elkaar
aanroept, is een prognose waar de ondernemer niet meer op wacht.

---

## Boekhoudpakketten: wat er gekoppeld is

Boekhoudpakketten zijn gelijkwaardig
(`../../../shared/connector-neutrality.md`). Wat er gekoppeld is, levert de
boekhoudgegevens.

| Bron | Wat hij levert |
|---|---|
| Digibloq | Openstaande debiteuren, crediteuren, banksaldi en de gegevens van de administratie, voor zover de koppeling ze aanbiedt. Neem toolnamen over uit de toollijst van de gekoppelde server |
| e-Boekhouden | Geen koppeling in deze plugin: via een CSV-export (openstaande posten, mutaties, saldi) of via `build-connector` |
| Exact Online | Geen koppeling in deze plugin: via een export of via `build-connector` |
| Moneybird | Openstaande verkoopfacturen, inkoopfacturen, saldi van financiële rekeningen en de gegevens van de administratie, voor zover de koppeling ze aanbiedt. Neem toolnamen over uit de toollijst van de gekoppelde server |
| Xero | Openstaande debiteuren (aged receivables), inkoopfacturen, banksaldi en de gegevens van de organisatie (valuta, boekjaar) |
| Zoho Books | Kas uit `list_bank_accounts` (`current_balance`, opgeteld over de actieve rekeningen); debiteuren uit `list_invoices` met `status=unpaid` en `due_date` per factuur (`response_option=1` voor het opgetelde saldo); crediteuren uit open `list_purchase_orders` plus `list_expenses` met `status=unbilled`; de gegevens van de organisatie via `get_organization`. **Geen object voor inkoopfacturen en geen kasstroomrapport:** terugkerende vaste lasten komen van de ondernemer of uit terugkerende uitgaven, en de prognose wordt gebouwd uit vervaldatums van facturen en verwachte datums van inkooporders, niet uit een prognose van het pakket. Zeg dat in de bronregel |

**Twee pakketten gekoppeld: lees beide, neem totalen uit één.** Vraag welke de
bron van waarheid is, zeg in de uitvoer welke, en neem elk totaal
(beginsaldo, debiteuren, crediteuren) uit dat pakket. Lees het andere alleen
voor details die alleen daar staan. Tel nooit hetzelfde getal uit twee
pakketten bij elkaar op.

**Kan het pakket geen beginsaldo geven** (geen bankrekeningen in de koppeling,
of een export zonder saldi), haal dan de debiteuren, crediteuren en
betalingstermijnen eruit en vraag de ondernemer om het banksaldo, of neem het
uit een rekeningafschrift. Boven de prognose "geen beginsaldo, alleen de
verandering" zetten is de eerlijke uitkomst als niemand het kan leveren.

Uit het boekhoudpakket: debiteuren met vervaldatums, crediteuren met
vervaldatums, terugkerende vaste lasten, de btw die in de periode betaald moet
worden, en het kassaldo.

Lees vóór het eerste totaal `../../../shared/boekhoudpakket-valkuilen.md`:
neem de crediteuren als totaal van de regel Crediteuren op de balans, en de
timing uit de ouderdomsanalyse per post tot de horizon van de prognose
(regels per vervaldatum, creditnota's apart). Een crediteurensamenvatting kan
creditnota's verrekenen en negatief worden, dus die is nooit de bron, en een
onbeperkte detailopvraging loopt over (valkuil 1).

---

## Shopify: wanneer het geld binnenkomt

Voor een webshop is dit vaak de grootste geldstroom, en het geld komt niet
binnen op het moment van de bestelling.

Haal bestellingen, uitbetalingen en het uitbetalingsschema op. Het verschil
tussen besteldatum en uitbetalingsdatum is waar het om gaat: een bedrijf met
€ 40.000 aan bestellingen deze week en twee dagen vertraging heeft een heel
ander beeld voor 30 dagen dan een bedrijf dat wekelijks wordt uitbetaald.

Reken met de uitbetalingsdatums, niet met de besteldatums. Besteldatums
gebruiken maakt een prognose die precies de uitbetalingsvertraging te
rooskleurig is, elke keer.

**Uitbetalingen zijn misschien niet leesbaar.** De rechten van de
Shopify-koppeling dekken Shopify Payments niet, dus het lezen van
uitbetalingen mislukt terwijl bestellingen wel lukken. Vraag de ondernemer dan
naar zijn uitbetalingsschema (dagelijks, wekelijks, de vertraging in dagen) en
reken daarmee, en zeg in de bronregel dat de timing van de ondernemer kwam.
Leid nooit een vertraging af uit besteldatums of uit wat bij een andere winkel
gebruikelijk is.

---

## Andere betaalproviders: Mollie en de bank

Veel Nederlandse webshops en dienstverleners ontvangen via Mollie (iDEAL,
kaart, SEPA-incasso) of rechtstreeks op de bank. Daar is geen koppeling voor in
deze plugin. Gebruik een CSV-export van de uitbetalingen of het
rekeningafschrift, of laat de ondernemer een koppeling maken via
`build-connector`. De regel blijft dezelfde: reken met de uitbetalingsdatum,
niet met de betaaldatum.

---

## Kaartuitgaven die nog niet zijn geboekt

De meest voorkomende reden dat een kasprognose stilletjes fout is: uitgaven
met de zakelijke creditcard die al zijn gedaan, maar nog niet in de boeken
staan.

Haal openstaande kaarttransacties en nog niet ingediende declaraties op (uit
het creditcardafschrift, of uit een kaart- of declaratiesysteem via export of
`build-connector`). Neem ze op als bekende uitgave, ook als er nog geen
boeking voor is.

**Het rekeningafschrift beantwoordt ook de vraag naar het beginsaldo.** Een
recent afschrift of een export van de bank maakt van "wat staat er nu op de
rekening" een getal uit een bron in plaats van een vraag. Dat is het verschil
tussen een antwoord over de lonen en een gok over de lonen.

Een declaratie kan zowel in het declaratiesysteem als op het kaartafschrift
staan. Tel hem één keer.

Zeg wat er is toegevoegd en waar het vandaan kwam:

```
In de uitgaven zit € 4.180 aan kaartuitgaven van het creditcardafschrift die
nog niet in Moneybird staan. Zonder die uitgaven zou deze prognose ongeveer
€ 4k te rooskleurig zijn.
```

Die zin is vaak de nuttigste regel van de hele uitvoer.

---

## Wat niet verandert

- De bandbreedte komt nog steeds uit het betaalgedrag van elke klant in het
  verleden
- Risico's noemen nog steeds de klant, het bedrag en het aantal dagen te laat
- De CSV-route wordt nog steeds volledig ondersteund en levert dezelfde
  prognose
- Verzin nooit een getal. Een bron die niets teruggaf, meld je bij naam als
  niet beschikbaar

---

## Bronnen melden

Zeg altijd waar de prognose op gebouwd is. Ondernemers nemen dit mee naar de
bank of een financier, en "gebaseerd op Moneybird en de uitbetalingen van
Shopify tot en met 27-07" maakt het verdedigbaar.

Noem ook wat er niet beschikbaar was:

```
Gebouwd op: Moneybird (debiteuren, crediteuren, vaste lasten), Shopify
(uitbetalingsmomenten), creditcardafschrift (nog niet geboekte kaartuitgaven).
Niet beschikbaar deze keer: Stripe, de toegang is verlopen. Omzet via Stripe
ontbreekt in deze ontvangsten.
```

De tweede helft is belangrijker dan de eerste. Een ondernemer die weet wat er
ontbreekt, kan het getal beoordelen. Een ondernemer die dat niet weet,
vertrouwt het volledig.
