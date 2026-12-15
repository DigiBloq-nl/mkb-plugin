> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Gegevensbronnen

Welk cijfer uit welke koppeling komt. Haal alles in één parallelle ronde op, nooit na elkaar.

---

## Het boekhoudpakket: de ruggengraat van de meeste rapporten

De meeste mkb-rapporten komen neer op de administratie. Welk pakket er ook gekoppeld is (Digibloq, Moneybird, Xero of Zoho Books), dat is de bron; ze zijn gelijkwaardig (`../../../shared/connector-neutrality.md`). E-Boekhouden en Exact Online komen binnen via `build-connector` of een export. Bedragen zijn in de valuta van het bedrijf, meestal euro (`../../../shared/currency-and-locale.md`).

### Cijferfamilies, voor elk pakket

| Cijferfamilie | Waar het vandaan komt |
|---|---|
| Omzet, kosten, resultaat | Winst-en-verliesrekening, uit de regels of de maanduitsplitsing, nooit uit een samenvattingsveld zonder de regels na te tellen (`../../../shared/boekhoudpakket-valkuilen.md`) |
| Omzet per vestiging, kostenplaats of project | Winst-en-verliesrekening met die uitsplitsing, als het pakket die bijhoudt |
| Ouderdomsanalyse debiteuren | Openstaande verkoopfacturen, altijd beperkt opgevraagd (zie hieronder) |
| Ouderdomsanalyse crediteuren | Openstaande inkoopfacturen op detailniveau, beperkt per leverancier of vervaldatum; deel ze zelf in termijnen in. Vertrouw een samenvatting niet als die creditnota's verrekent tot negatieve achterstanden |
| Geldpositie | Balans of banksaldi |
| Omzet per klant | Verkoopfacturen per klant, met totaalregels eruit gefilterd (zie hieronder) |
| Omzet per artikel | Verkoopfacturen per artikel, of de webwinkel |
| Loonkosten | Loonkostenrekeningen in de winst-en-verliesrekening |
| Btw | Btw-rekeningen of een btw-overzicht per tijdvak, als het pakket dat geeft |

**Terugval:** geeft het pakket niets terug, meldt het dat er wordt gesynchroniseerd, of komt er een fout over toegang, zet de betreffende cijfers dan op "n.v.t., <pakket> niet beschikbaar" en ga door met de andere bronnen. Probeer niet in een lus opnieuw en vraag de ondernemer niet midden in het rapport om opnieuw te koppelen.

### Ouderdomsanalyses altijd beperkt opvragen

Een onbeperkte opvraging van openstaande posten gaat mis bij elke echte administratie. Bij een middelgrote administratie is het antwoord te groot voor de uitvoer van de tool en komt het als iets onbruikbaars terug. Dat is geen randgeval; het is wat er gebeurt bij een bedrijf met een paar honderd klanten.

Geef altijd beperkingen mee. De drie die ertoe doen:

- een maximum aantal regels, zodat alleen de grootste saldi terugkomen
- een minimum aantal dagen over de vervaldatum, zodat wat nog niet vervallen is wegvalt
- een minimumbedrag, zodat de lange staart van kleine saldi wegvalt

Voor een rapport is "de twintig grootste saldi die minstens één dag over de vervaldatum zijn" de bruikbare vorm, en die past altijd. Heeft de ondernemer echt elke regel nodig, vraag dan per klant op in plaats van de hele administratie in één keer.

Dezelfde regel geldt voor crediteuren: beperk per leverancier of vervaldatum.

En pas valkuil 1 uit `../../../shared/boekhoudpakket-valkuilen.md` toe: een samenvatting bij een beperkte opvraging kan alleen over de teruggekomen regels gaan. Haal het totaal uit een onbeperkte telling of uit de balans, niet uit de samenvatting van een top 20.

### Omzet per klant kan hoofdklanten dubbel tellen

Sommige pakketten geven bij een klant met onderliggende projecten of vestigingen twee regels terug: een regel voor de hoofdklant en een aparte totaalregel voor dezelfde hoofdklant, met hetzelfde bedrag.

Naïef gelezen staat zo'n klant twee keer in je ranglijst, en is elk concentratiecijfer te hoog.

Haal regels die als totaal zijn gemarkeerd weg voordat je rangschikt, optelt of concentratie berekent. Controleer daarna dat de som van de klanten gelijk is aan de totale omzet.

### Per pakket

- **Digibloq:** gebruik wat de toollijst van de gekoppelde server biedt. Veldnamen staan in de toolbeschrijving; neem ze daaruit over en raad ze niet.
- **Moneybird:** gebruik wat de toollijst van de gekoppelde server biedt. Er zijn voor Moneybird nog geen valkuilen in aanroepvorm vastgesteld (`../../../shared/connector-call-shapes.md`); controleer totalen dus extra door de regels na te tellen.
- **Xero:** dezelfde cijferfamilies, uit `get_profit_and_loss` (omzet, kosten, resultaat per periode), `get_aged_receivables` (ouderdomsanalyse debiteuren, met dezelfde beperkingsregels) en `get_bills` (crediteuren). De gegevens van de organisatie geven de basisvaluta en het boekjaar, zodat periodes kloppen met het boekjaar van het bedrijf.
- **Zoho Books:** zie het eigen deel hieronder.
- **E-Boekhouden, Exact Online:** via `build-connector` of een export (winst-en-verliesrekening, openstaande posten, grootboekmutaties als CSV of Excel). Daarna gelden dezelfde controles.

---

## Zoho Books

Leest op documentniveau, zonder rapportendpoints: de cijferfamilies worden uit lijsten
samengesteld, en het rapport zegt dat.

| Cijferfamilie | Waar het vandaan komt |
|---|---|
| Omzet (gefactureerd) | `list_invoices` per periode met `response_option=3` voor het opgetelde totaal; per klant via `customer_id`, per artikel via `item_id` |
| Kosten | `list_expenses` per periode, gegroepeerd op `account_name` of `vendor_name` |
| Ouderdomsanalyse debiteuren | `list_invoices` met `status=overdue`, ingedeeld op `due_date`; `list_contacts` met `filter_by=Invoice.OverDue` voor `outstanding_receivable_amount` per klant |
| Crediteuren (open verplichtingen) | Open `list_purchase_orders`, plus `list_expenses` met `status=unbilled` |
| Geldpositie | `list_bank_accounts`: `current_balance` per actieve rekening |
| Omzet per klant of artikel | `list_invoices` gegroepeerd op `customer_name` of op regel `item_name`; `list_sales_orders` voor orders die nog niet zijn gefactureerd |
| Loonkosten | Niet beschikbaar: geen winst-en-verliesrekening. Neem het uit de loonjournaalpost van de salarisadministratie of uit een export |

- **Geen endpoints voor winst-en-verliesrekening, kasstroom of ouderdomsanalyse.** "Resultaat" is gefactureerde omzet min geboekte kosten, en heet zo; een echte winst-en-verliesrekening komt uit de rapportexport.
- **Geen inkoopfacturen als object en geen betalingen aan leveranciers.** Crediteuren zijn alleen inkooporders en kosten.
- **Geen bankmutaties.** Alleen saldi, met per rekening het aantal `uncategorized_transactions`.
- De organisatiegegevens (`get_organization`) geven `country_code`, `currency_code` en `fiscal_year_start_month`, zodat periodes kloppen met het boekjaar van het bedrijf.

---

## Het CRM: pijplijn en klanten

HubSpot, Monday.com of Zoho CRM, welke er gekoppeld is.

| Cijferfamilie | Waar het vandaan komt |
|---|---|
| Aantal deals per fase | Deals zoeken in het CRM |
| Slagingspercentage, doorlooptijd | Deals met sluitdatum en uitkomst |
| Gewogen pijplijn | Dealwaarde maal de kans van de fase |
| Nieuwe contacten, herkomst van leads | Contacten met aanmaakdatum en bron |
| Prestaties per eigenaar | Deals per eigenaar |

**Let op:** dealwaarden in een CRM zijn verwachtingen. Combineert een rapport CRM- en boekhoudgegevens, dan komt de omzet altijd uit de administratie. Zeg bij elk getal uit welke bron het komt.

---

## Betalingen

| Bron | Waar het goed voor is |
|---|---|
| PayPal | Uitbetalingen, kosten, geschillen, transactiedetail |
| Stripe | Uitbetalingen, kosten, terugbetalingen, abonnementsomzet |
| Mollie, de eigen bank | Via een export (CSV van transacties of bankmutaties), of via `build-connector` |

**Risico op dubbeltelling.** Een Shopify-bestelling die via Stripe is betaald, staat in beide. Kies per rapport één systeem als bron voor de omzet, zeg die keuze in de samenvatting, en gebruik het andere alleen voor kosten en timing. Let ook op btw: betaalplatforms tonen bedragen inclusief btw, de administratie exclusief.

---

## Shopify

Bestellingen, omzet per artikel, prestaties per variant, verzendstatus, terugbetalingen. De beste bron voor alles wat per product wordt ingedeeld.

Inkoopwaarde staat meestal niet in Shopify. Margecijfers hebben het boekhoudpakket of een geüpload kostenbestand nodig.

---

## De route met een geüpload bestand

**Dit is een volwaardige werkwijze, geen noodoplossing.** Veel ondernemers hebben veel losse pakketten en geen nette koppeling.

Als geen koppeling een cijfer dekt:

1. Zeg gewoon wat je nodig hebt: "Exporteer je omzetoverzicht over de periode en zet het hier neer."
2. Accepteer CSV of XLSX. Lees de kopregel en koppel de kolommen aan de cijfers uit de specificatie. Let op Nederlandse getalnotatie (komma voor decimalen, punt voor duizendtallen) en lees bedragen niet verkeerd in.
3. Ontbreekt een benodigde kolom, noem hem dan precies ("er is geen kolom met inkoopwaarde, dus ik kan de marge niet berekenen") in plaats van het cijfer stil weg te laten.
4. Leg de kolomkoppeling van het bestand vast in de opgeslagen specificatie, zodat de volgende run hem kan hergebruiken.

Een rapport uit een bestand is een echt rapport. Lever dezelfde samenvatting en dezelfde werkmap.

---

## Regel voor parallel ophalen

Elke bronaanroep gaat in één ronde de deur uit. Rapporten raken vaak vier of vijf systemen, en na elkaar ophalen maakt van een skill van dertig seconden een wachttijd van twee minuten waar ondernemers niet twee keer voor gaan zitten.

Noteer fouten intern. Laat ze zien in de bijlage van het rapport, nooit midden in de uitvoer.
