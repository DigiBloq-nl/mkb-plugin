> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Naslag: uitbetalingen van betaalproviders

## Inhoud

- [PayPal](#paypal)
- [Stripe](#stripe)
- [Andere providers via export](#andere-providers-via-export)
- [Aansluitlogica (alle providers)](#aansluitlogica-alle-providers)

---

## PayPal

### Opbouw van het uitbetalingsrapport

De PayPal-koppeling geeft een rapport met **transactiegeschiedenis** of
**uitbetalingen**. Belangrijke velden:

| Veld | Toelichting |
|---|---|
| `transaction_info.transaction_id` | Transactie-ID van PayPal |
| `transaction_info.transaction_initiation_date` | Wanneer de transactie plaatsvond |
| `transaction_info.transaction_amount.value` | Bruto bedrag (positief is geld binnen) |
| `transaction_info.fee_amount.value` | Kosten van PayPal (negatief) |
| `transaction_info.transaction_status` | Gebruik alleen `S` (geslaagd) en `P` (in behandeling) |
| `payer_info.email_address` | E-mailadres van de klant, handig om te koppelen |

**Uitbetalingsdatum tegenover transactiedatum:** PayPal betaalt in bundels
uit. Een verkoop op 28 april komt misschien pas op 2 mei op de bank. Vergelijk
op **uitbetalingsdatum** met de bijschrijvingen in de administratie, niet op
transactiedatum.

**Terugbetalingen:** verschijnen als negatieve bedragen met
`transaction_type` = `T1107` of `T1114`. Ze horen de oorspronkelijke verkoop
te verrekenen; meld een terugbetaling niet als verschil met de administratie,
tenzij er in de administratie geen bijbehorende creditnota is.

**Vastgehouden geld:** transacties met status `F` (geld vastgehouden) zijn nog
niet uitbetaald. Noteer ze apart; ze komen in de uitbetaling van volgende
maand.

---

## Stripe

### Opbouw van het uitbetalingsrapport

Stripe noemt deze **Payouts**. De Stripe-koppeling geeft uitbetalingsobjecten
plus de saldotransacties binnen elke uitbetaling.

Belangrijke velden:

| Veld | Toelichting |
|---|---|
| `id` | ID van de uitbetaling |
| `arrival_date` | Unix-tijdstempel van de datum waarop het geld op de bank komt |
| `amount` | Netto uitbetaling in centen (kosten al afgetrokken) |
| `status` | Gebruik alleen `paid` voor de aansluiting |

**Kosten bij Stripe:** de kosten worden afgetrokken vóór de uitbetaling.
Vergelijk netto bedragen.

**Stripe Connect of platformaccounts:** draait de ondernemer een platform op
Stripe Connect, dan kunnen losse uitbetalingen er ongewoon uitzien. Vraag de
ondernemer welk soort Stripe-account hij heeft als de uitbetalingen niet
passen bij wat je verwacht.

---

## Andere providers via export

Mollie, Square, Adyen, SumUp en andere providers hebben geen koppeling in deze
plugin. Vraag de ondernemer om een export van de uitbetalingen (of
"settlements") over de maand, met per uitbetaling:

- de datum waarop het geld op de bank kwam
- het netto uitbetaalde bedrag
- de afgetrokken kosten (aparte kolom)
- terugbetalingen en terugboekingen (chargebacks) als aparte regels

Kolomnamen verschillen per provider; toon de kopregel en laat de koppeling van
kolommen bevestigen voordat je aansluit. Of de bedragen bruto of netto zijn,
lees je uit de export zelf of vraag je; neem het niet aan. Een export zonder
kolom voor kosten kan niet netto met netto worden vergeleken; zeg dat.

---

## Aansluitlogica (alle providers)

Gebruik deze logica om uitbetalingen van providers te vergelijken met
bijschrijvingen in de administratie:

```
voor elke uitbetaling van de provider in de maand:
    zoek een bijschrijving in de administratie waarvoor:
        abs(bijschrijving.bedrag - provider.netto_bedrag) < 0,50
        EN abs(bijschrijving.datum - provider.datum_op_bank) <= 2 dagen

    als gevonden:
        markeer als RECONCILED
    anders als abs(bijschrijving.bedrag - provider.netto_bedrag) < 0,50 (alleen de datum wijkt af):
        meld als DATE_MISMATCH (meestal een verschil in timing, lage prioriteit)
    anders als de uitbetaling helemaal niet is gekoppeld:
        meld als MISSING_IN_LEDGER
    anders als een bijschrijving aan geen enkele uitbetaling is gekoppeld:
        meld als UNMATCHED_DEPOSIT (kan een overboeking, iDEAL-betaling of andere inkomst zijn)
```

**Bedrijven met meerdere providers:** draai deze logica per provider, en tel
daarna de meldingen op. Een bijschrijving die niet bij PayPal past, kan terecht
een uitbetaling van Stripe of Mollie zijn; meld hem pas als je alle gekoppelde
of aangeleverde providers hebt bekeken.
