> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Meer bronnen

Meer systemen aangesloten. Dezelfde volgorde, hetzelfde pakket.

---

## Boekhoudpakket: wat er gekoppeld is

Boekhoudpakketten zijn gelijkwaardig
(`../../../shared/connector-neutrality.md`). Wat er gekoppeld is, draait de
afsluiting.

| Bron | Wat hij levert |
|---|---|
| Digibloq | Winst-en-verliesrekening, facturen, boekingen en bankmutaties, voor zover de koppeling ze aanbiedt. Neem toolnamen over uit de toollijst van de gekoppelde server |
| e-Boekhouden | Geen koppeling in deze plugin: de winst-en-verliesrekening en de mutaties per grootboekrekening als export, of via `build-connector` |
| Exact Online | Geen koppeling in deze plugin: dezelfde twee exports, of via `build-connector` |
| Moneybird | Facturen, inkoopfacturen en bonnen, financiële mutaties en rapporten, voor zover de koppeling ze aanbiedt. Neem toolnamen over uit de toollijst van de gekoppelde server |
| QuickBooks | Geen koppeling in deze plugin: exports, uitgewerkt in [quickbooks-reconcile.md](quickbooks-reconcile.md) |
| Xero | Winst-en-verliesrekening, inkoopfacturen, verkoopfacturen, bankwachtrij; uitgewerkt in [xero-reconcile.md](xero-reconcile.md) |
| Zoho Books | Verkoopfacturen, uitgaven, inkooporders, klantbetalingen, saldi van bank en kas met per rekening een aantal niet gecategoriseerde regels. Geen object voor inkoopfacturen, geen bankmutaties, geen rapporten: de winst-en-verliesrekening en het rekeningafschrift komen als export; uitgewerkt in [zoho-books-reconcile.md](zoho-books-reconcile.md) |

**Twee pakketten gekoppeld: lees beide, neem totalen uit één.** Vraag in welk
pakket de boeken staan die worden afgesloten en noem het in het pakket als bron
van waarheid. Lees het andere voor wat alleen daar staat (bankmutaties die het
eerste mist, een lijst met inkoopfacturen), maar elk totaal, en de aansluiting
zelf, gaat tegen het genoemde pakket. Sluit nooit tegen beide aan, en tel nooit
een getal uit twee pakketten bij elkaar op: dan tel je dubbel.

---

## Aansluiting van Shopify-uitbetalingen

Een volwaardige schakel, en een gewone bron van onverklaarde verschillen.

De valkuil: een bestelling, de uitbetaling en de kosten komen allemaal op
verschillende datums en met verschillende bedragen binnen. De bruto waarde van
bestellingen aansluiten met een netto uitbetaling sluit nooit, en het verschil
is geen fout.

Haal drie dingen apart op:

- **Bestellingen**: bruto, per datum
- **Uitbetalingen**: netto, per uitbetalingsdatum
- **Kosten en terugbetalingen**: het verschil tussen de twee

Sluit daarna uitbetalingen aan met de bank, en bestellingen met de omzet. Dat
zijn twee verschillende aansluitingen, en wie ze door elkaar haalt, krijgt elke
maand een spookverschil.

Mislukt het lezen van uitbetalingen (de rechten van de koppeling dekken Shopify
Payments niet), dan draait de aansluiting van bestellingen met omzet nog
steeds; de aansluiting van uitbetalingen met de bank gebruikt het
uitbetalingsrapport dat de ondernemer uit Shopify exporteert, of staat deze
maand op de lijst als niet aangesloten. Zeg welke van de twee.

```
Shopify: € 38.400 aan bestellingen, € 36.910 uitbetaald, € 1.490 aan kosten en
terugbetalingen. Uitbetalingen sluiten aan met de bank. Kosten zijn geboekt op
transactiekosten.
```

---

## Kaart- en declaratiegegevens

Uitgaven met de zakelijke creditcard en declaraties. Die dichten het gat tussen
wat er echt is uitgegeven en wat er is geboekt. Er is geen kaart- of
declaratiekoppeling in deze plugin; gebruik het creditcardafschrift, een
export uit het declaratiesysteem, of een koppeling via `build-connector`.

Haal openstaande transacties en nog niet ingediende declaraties op, en meld
alles wat niet is geboekt als open punt in het afsluitpakket in plaats van het
te laten verdwijnen:

```
Open punten:
  € 4.180 aan kaartuitgaven, 23 transacties, nog niet geboekt
  € 610 aan ingediende declaraties, nog niet goedgekeurd
```

Een ondernemer die de maand afsluit zonder die te zien, sluit af op een getal
dat niet klopt.

Twee dingen om vast te houden bij het ophalen:

- **Uitgaven zonder bon.** Een filter op "heeft bon" laat zien waar het bewijs
  ontbreekt: "€ 2.140 over 17 uitgaven zonder bijgevoegde bon" is een regel in
  het pakket waar een accountant echt iets mee doet.
- **De afsluiting schrijft niet.** Kan een kaart- of declaratiesysteem facturen
  goedkeuren of klaarzetten voor synchronisatie, dan hoort dat bij
  `ap-processor`, achter het eigen betaalmoment. Hier wordt alleen gelezen:
  kaartuitgaven, status van facturen en saldi. Declaraties kunnen op twee
  plekken staan; tel ze één keer.

---

## Lonen: uit de salarisadministratie

Er is geen salariskoppeling in deze plugin. Stap 5a leest de totalen van de
maand uit wat de salarisadministratie aanlevert: een export of de
loonjournaalpost uit een salarispakket (zoals Loket of Nmbrs, via export of
`build-connector`), of het overzicht van de accountant.

| Bron | Wat je gebruikt |
|---|---|
| Loonjournaalpost of loonstaat over de maand | Totalen brutoloon, af te dragen loonheffingen, werkgeverslasten, nettoloon, en de datum van elke loonrun |
| Facturen van zzp'ers en uitzendkrachten | Komen als inkoopfacturen binnen via `ap-processor`, niet via de salarisadministratie; neem ze niet op in de looncontrole |

Neem alleen verwerkte loonruns mee; een run die nog niet is verwerkt, is een
plan en geen betaling, en hoort bij `payroll-prep`. Neem de bedragen over
zoals ze in de bron staan; bereken geen loon of loonheffing
(`../../../shared/nl-fiscaal-kader.md`).

**De controle.** Loonkosten uit de bron, vergeleken met de loonkostenregels
in de administratie over de maand:

```
Lonen (loonjournaalpost): 1 run, € 18.420 bruto, € 1.660 werkgeverslasten,
€ 14.210 netto.
Loonkosten in de administratie: € 18.270. Verschil € 150: de correctie van
28-03 is in april geboekt.
```

**Wat nooit het pakket in gaat:** namen van medewerkers, uurlonen, uren,
inhoudingen, adressen, BSN's of enig bedrag per persoon. De bron bevat ze; de
afsluiting heeft ze niet nodig en neemt ze niet over.

---

## Wat niet verandert

- De volgorde van aansluiten, de toelichting en de vorm van het pakket
- Het zoeken naar dubbele boekingen en het omgaan met gesplitste transacties
- De route via CSV en rekeningafschrift, die nog steeds een volledige
  afsluiting oplevert
- Verzin nooit een getal. Een bron die niet beschikbaar is, wordt bij naam
  genoemd, en het pakket zegt dat

---

## De bronnen noemen in het pakket

Het afsluitpakket wordt doorgestuurd naar boekhouders, accountants en
financiers. Het moet zeggen waar het op gebouwd is en wat er niet beschikbaar
was:

```
Aangesloten: Moneybird (administratie: verkoopfacturen, inkoopfacturen en
bankmutaties), Shopify (uitbetalingen), PayPal, creditcardafschrift.
Niet beschikbaar: Stripe, de toegang is verlopen op 24-07. Stripe-activiteit
zit niet in deze afsluiting.
```

Noem het pakket en, waar de mutaties uit delen zijn samengesteld, welke delen.

De tweede regel beschermt de ondernemer. Een pakket dat stilletjes een
betaalprovider weglaat, is erger dan een pakket dat zegt dat het dat deed.
