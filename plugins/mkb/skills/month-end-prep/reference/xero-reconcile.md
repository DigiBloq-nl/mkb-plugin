> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Xero: naslag voor de aansluiting

Zelfde volgorde van afsluiten, zelfde pakket; wat je leest en het signaal
"heeft aandacht nodig" verschillen omdat het gegevensmodel van Xero anders is.

**De toolnamen hieronder komen uit de gepubliceerde toollijst van de
Xero-koppeling. Controleer ze tegen de gekoppelde server voor de eerste echte
afsluiting.**

---

## Rapporten om op te halen

### Winst-en-verliesrekening

`get_profit_and_loss` voor de maand, eerste tot en met laatste dag. Op
factuurbasis, tenzij de ondernemer op kasbasis werkt. Dezelfde velden voor
verderop: totale omzet, brutowinst, nettoresultaat, totale bedrijfskosten.

### De mutaties: wat "elke regel" betekent in Xero

Xero heeft geen enkele opvraging voor alle mutaties van een maand. De mutaties
voor de afsluiting bestaan uit drie delen, apart opgehaald:

| Deel | Tool | Wat erin staat |
|---|---|---|
| Inkoopfacturen | `get_bills` met `include_line_items=true` | Facturen van leveranciers, betaald en onbetaald |
| Verkoopfacturen | `get_invoices` met `include_line_items=true` | Facturen aan klanten, betaald en onbetaald |
| Bankwachtrij | `get_bank_account_transactions` | Regels uit de bankkoppeling, afgeletterd en niet afgeletterd |

`get_bank_account_transactions` is op zich niet het overzicht van de maand;
de eigen beschrijving van de tool zegt dat je hem niet zo moet gebruiken.
Inkoop- en verkoopfacturen bevatten de geboekte details; de bankwachtrij laat
zien wat wel en niet is gekoppeld.

**Noem de afbakening in het pakket.** De regel "Aangesloten" luidt: *"Xero
(administratie: inkoopfacturen, verkoopfacturen en bankmutaties van de
maand)."* Een accountant die het pakket leest, moet weten dat de mutaties zijn
samengesteld uit documenten plus bankregels, en niet als één rapport zijn
geëxporteerd.

Belangrijke velden:

| Veld | Toelichting |
|---|---|
| `date` | Datum van document of bankregel |
| `status` | `AUTHORISED` (goedgekeurd, onbetaald), `PAID`, `DRAFT`, `VOIDED`. Concepten tellen niet mee in de afsluiting |
| `contact.name` | Leverancier of klant |
| `total` | Totaal van het document; vergelijk met het bedrag van de bankregel bij het koppelen |
| `account_code` | Grootboekrekening op elke regel |
| `line_item_cardinality` | Aantal regels op het document. Meer dan 1 betekent een splitsing |
| `has_attachments` | Alleen aanwezig met `include_line_items=true` |
| `is_reconciled` (bankregel) | Of de regel uit de bankkoppeling aan een document is gekoppeld |

---

## Het signaal "heeft aandacht nodig": niet afgeletterde bankregels

Xero vraagt een grootboekrekening zodra een bankregel wordt afgeletterd, dus
categorieën als "niet gecategoriseerd" komen niet voor. Het signaal dat ermee
overeenkomt, zijn **bankregels die aan het einde van de maand nog niet zijn
afgeletterd**: geld dat is bewogen maar nog niet aan een inkoopfactuur,
verkoopfactuur of losse uitgave of ontvangst is gekoppeld.

Stap 2 meldt bij een Xero-administratie:

```
Niet afgeletterde bankregels:   14 regels, € 6.240 over 2 rekeningen
```

en zet ze in een lijst die de ondernemer in Xero aflettert voordat de
afsluiting verdergaat. De regel "Heeft aandacht nodig" in de samenvatting van
stap 6 bevat dit aantal.

Toon een niet afgeletterde regel niet als fout. Het is werk dat nog niet is
gedaan, en de ondernemer kan er een reden voor hebben (een uitbetaling die nog
niet is opgesplitst, een inkoopfactuur die nog niet is ingevoerd). Noem het,
tel het, en laat hem beslissen.

---

## Dubbele zoeken: in documenten, niet in bankregels

Een inkoopfactuur die twee keer in Xero is ingevoerd, staat als twee
`AUTHORISED`-documenten en levert **geen bankregel op tot er een van wordt
betaald**. Zoeken in de bank kan hem niet zien. Bij een Xero-administratie
zoekt stap 4 in inkoop- en verkoopfacturen:

Markeer een paar als vermoedelijk dubbel als alle vier gelden:

- Zelfde `contact.name`
- Zelfde `total` (binnen 0,01 in de valuta van het bedrijf)
- Gedateerd binnen 5 kalenderdagen van elkaar
- Beide onbetaald (`AUTHORISED`), of een onbetaald en een betaald binnen de
  periode

Leg de paren voor aan de ondernemer, net als bij de andere pakketten.
Wekelijkse facturen van dezelfde leverancier zijn het gewone vals-positieve
geval.

**Een splitsing is één document.** Een inkoopfactuur met meerdere regels is één
document met `line_item_cardinality` groter dan 1. De regel "groepeer op
transactie-ID voordat je vergelijkt" wordt hier "vergelijk documenten, nooit
regels". Twee regels op één factuur zijn nooit een dubbel paar.

---

## Bonnen: eerst het document, dan de map

Xero bewaart bijlagen bij de inkoop- of verkoopfactuur. Lees voordat je een map
met bonnen doorzoekt (stap 5) `has_attachments` bij elk uitgavendocument boven
de aandachtsgrens. Het veld komt alleen terug als je `include_line_items=true`
meegeeft aan `get_bills` en `get_invoices`; zonder die parameter ontbreekt het
veld en lijkt elk document zonder bon.

- `has_attachments = true`: "bon aanwezig (Xero)"
- `false`: val terug op de map, en daarna op de ondernemer vragen

Betalingen die direct uit de bankkoppeling zijn geboekt zonder inkoopfactuur
erachter (een losse uitgave), hebben geen document om iets aan te hangen.
Behandel die als een uitgave zonder bijlage.

---

## Uitbetalingen van providers: de uitbetaling is al een regel

Xero-gebruikers ontvangen uitbetalingen van Stripe, PayPal en andere providers
meestal via een bankkoppeling. De uitbetaling staat dus al als bankregel in de
administratie, en de vraag bij het aansluiten is of die regel is gekoppeld,
niet of er een regel bestaat.

Stap 3 bij een Xero-administratie:

1. Zoek bij de niet afgeletterde bankmutaties regels waarvan de begunstigde of
   het kenmerk een provider noemt (Stripe, PayPal, Shopify Payments, Mollie).
2. Zet ze per provider in de lijst met acties: *"Stripe: 4 uitbetalingen,
   € 3.180, niet afgeletterd."*
3. Vergelijk afgeletterde regels van providers zoals gewoonlijk netto met netto
   met het uitbetalingsrapport van de provider, om de kosten te controleren.
   Houd de CSV-route voor een provider zonder bankkoppeling, of als de
   ondernemer de kosten gecontroleerd wil hebben.

Een uitbetaling zonder enige bankregel (bankkoppeling niet ingesteld, of een
bank die handmatig wordt ingevoerd) valt terug op de CSV-vergelijking in
[paypal-settlements.md](paypal-settlements.md).

---

## Land, valuta en boekjaar

`get_organisation_info` geeft de basisvaluta en het land van de organisatie;
`get_organisation_financial_year` geeft het einde van het boekjaar. Lees ze één
keer aan het begin van de afsluiting als de bedrijfscontext ze nog niet heeft,
en gebruik ze voor:

- Elk bedrag in het pakket (`€ 12.400` bij euro, met de ISO-code bij een andere
  valuta)
- De drempels 0,50, 0,01 en 25, die in de basisvaluta zijn
- Of stap 9 `/tax-prep` überhaupt aanbiedt (alleen bij `Country` NL)

De regel staat in `../../../shared/currency-and-locale.md`.

---

## Als Xero niet gekoppeld of niet geautoriseerd is

Neem deze route alleen als geen enkele Xero-ingang werkt. Een niet
geautoriseerde `mkb:xero` naast een werkende eigen Xero-koppeling van de
ondernemer betekent dat Xero gekoppeld is: roep de ingang van de ondernemer aan
(`../../../shared/connector-neutrality.md`, "Eén koppeling, twee
registraties").

Vraag om **twee exports** uit Xero: het rapport **Profit and Loss** voor de
maand, en het rapport **Account Transactions** met alle rekeningen geselecteerd
voor dezelfde periode. Het ene bevat het andere niet. Het rapport Account
Transactions zijn de mutaties; niet afgeletterde regels staan er niet in, dus
vraag de ondernemer als derde punt om het aantal niet afgeletterde regels uit
het scherm voor bankaansluiting, of zeg in het pakket dat het niet beschikbaar
was.

---

## Pagina's en grenzen

Elke opvraging geeft één pagina. Vraag de maand op met één aanroep per
bankrekening en één per documentsoort, en blader door tot het antwoord zegt dat
er niets meer is. Stop niet bij de eerste pagina om de mutaties dan compleet te
noemen.
