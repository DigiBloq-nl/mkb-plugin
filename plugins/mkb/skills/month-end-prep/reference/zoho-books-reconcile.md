> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Zoho Books: naslag voor de aansluiting

Hoort bij [xero-reconcile.md](xero-reconcile.md). Zelfde volgorde van
afsluiten, zelfde pakket; wat je leest en het signaal "heeft aandacht nodig"
verschillen omdat de koppeling iets anders aanbiedt.

Elke aanroep vraagt `organization_id`; haal die één keer op met
`list_organizations` (of `get_organization`, dat ook de velden voor land en
valuta geeft) en gebruik hem opnieuw.

---

## Wat de koppeling wel en niet bevat

| Wel | Niet |
|---|---|
| Verkoopfacturen, offertes, verkooporders, klantbetalingen | Inkoopfacturen, betalingen aan leveranciers |
| Uitgaven, inkooporders | Bankmutaties of een bankkoppeling |
| Bank- en kasrekeningen met saldi en een aantal niet gecategoriseerde regels | Memoriaalboekingen |
| Contacten (klanten en leveranciers) | Rapporten: winst-en-verliesrekening, kasstroom, ouderdomsanalyse |
| Rekeningschema met saldi (`list_chart_of_accounts` met `showbalance`) | |
| Gegevens van de organisatie: land, valuta, begin van het boekjaar | |

Zeg dit in het pakket: een accountant moet weten welke delen uit de koppeling
kwamen en welke uit een export.

---

## Rapporten om op te halen

### Winst-en-verliesrekening: uit een export

Er is geen opvraging voor de winst-en-verliesrekening. Vraag om de export van
de **Profit and Loss** (Reports, Profit and Loss, Export, de maand) voordat
stap 2 draait, ook als de koppeling werkt. Zeg in één regel waarom: *"Zoho
Books geeft geen rapporten via de koppeling, dus ik heb de export van de
winst-en-verliesrekening nodig; de rest kan ik zelf lezen."*

Een vervanging als de ondernemer niet kan exporteren: gefactureerde omzet uit
`list_invoices` (`date_start`/`date_end`, `response_option=3` voor het
opgetelde `total`) min geboekte uitgaven uit `list_expenses` over dezelfde
periode. Noem het overal waar het staat *"gefactureerd min geboekt, geen
winst-en-verliesrekening"*.

### De mutaties: drie documentlijsten

| Deel | Tool | Wat erin staat |
|---|---|---|
| Verkoopfacturen | `list_invoices` met `date_start` / `date_end`, `per_page` tot 200 | Facturen aan klanten, elke status; filter `status` op `paid`, `unpaid`, `overdue`, `draft`, `void` |
| Uitgaven | `list_expenses` met `date_start` / `date_end` | Uitgegeven geld, geboekt op een `account_name`, met `vendor_name` en `status` |
| Inkooporders | `list_purchase_orders` voor de maand | Open verplichtingen aan leveranciers |

Laat documenten met `draft` en `void` buiten de afsluiting. Blader tot
`page_context.has_more_page` false is; één pagina is niet de hele maand.

Belangrijke velden:

| Veld | Toelichting |
|---|---|
| `date`, `due_date` | Datums van het document |
| `status`, `current_sub_status` | `overdue` geeft `due_days` als tekst ("Overdue by 323 days") |
| `customer_name` / `vendor_name` | Tegenpartij |
| `total`, `balance` | Totaal van het document en wat er nog openstaat |
| `has_attachment` | Bon of document bijgevoegd |
| `reminders_sent`, `last_reminder_sent_date` | Geschiedenis van herinneringen |
| `currency_code`, `exchange_rate` | Per document; velden met `bcy_` zijn in de basisvaluta |

---

## Het signaal "heeft aandacht nodig": niet gecategoriseerde transacties per rekening

`list_bank_accounts` (`filter_by=Status.Active`) geeft elke bank- en
kasrekening met `current_balance`, `bank_balance` en
`uncategorized_transactions`. Dat aantal is het signaal: regels uit de
bankkoppeling die de ondernemer nog niet heeft geboekt.

Stap 2 meldt bij een Zoho Books-administratie:

```
Niet gecategoriseerde banktransacties:   9 over 2 rekeningen (Betaalrekening 7, Spaarrekening 2)
```

De regels zelf kunnen niet via de koppeling worden opgevraagd. Noem de
ondernemer het aantal en de rekening, en zeg dat ze in Zoho Books worden
gecategoriseerd (Banking, de rekening, Uncategorized) voordat de afsluiting
verdergaat. De regel "Heeft aandacht nodig" in de samenvatting van stap 6
bevat dit aantal.

`Undeposited Funds` is in deze lijst een kasrekening, geen bank. Een groot
saldo daarop aan het einde van de maand betekent ontvangen klantbetalingen die
nog niet op de bank zijn gezet; noem het als open punt, niet als geld in kas.

---

## Dubbele zoeken: in documenten

Zelfde regel als bij Xero: een document dat twee keer is ingevoerd, is twee
documenten. Stap 4 zoekt apart in verkoopfacturen en uitgaven:

- Zelfde `customer_name` (verkoopfacturen) of `vendor_name` (uitgaven)
- Zelfde `total` (binnen 0,01 in de basisvaluta)
- Gedateerd binnen 5 kalenderdagen van elkaar
- Beide onbetaald, of een betaald binnen de periode

Terugkerende uitgaven (`recurring_expense_id` gevuld) en facturen die uit een
terugkerende factuur zijn gemaakt (`recurring_invoice_id` gevuld) zijn het
gewone vals-positieve geval; toon het ID zodat de ondernemer ziet waarom.

---

## Bonnen: eerst het document, dan de map

`has_attachment` bij verkoopfacturen en uitgaven zegt of er een bestand is
bijgevoegd. Lees het eerst, boven de aandachtsgrens:

- `true`: "bon aanwezig (Zoho Books)"
- `false`: val terug op de map, en daarna op de ondernemer vragen

---

## Uitbetalingen van providers: geen bankkoppeling, dus de CSV-vergelijking

De koppeling heeft geen lijst met bankmutaties, dus een uitbetaling is niet
als regel in de administratie te vinden. Stap 3 gaat bij Zoho Books meteen naar
de CSV-vergelijking in [paypal-settlements.md](paypal-settlements.md): het
uitbetalingsrapport van de provider tegen het **rekeningafschrift van de bank**
dat de ondernemer uploadt. Vraag om het afschrift in hetzelfde verzoek als de
export van de winst-en-verliesrekening.

Twee dingen die de koppeling voor deze stap wel levert:

- `list_customer_payments` voor de maand: betalingen die op facturen zijn
  geboekt, met `payment_mode` en `reference_number`. Een uitbetaling van een
  provider die als klantbetaling is geboekt, staat hier.
- Verkoopfacturen hebben `payment_options.payment_gateways`: welke
  betaaldiensten (Stripe, PayPal) de factuur accepteerde. Daaraan zie je van
  welke provider je de uitbetaling mag verwachten.

---

## Land, valuta en boekjaar

`get_organization` geeft `country_code`, `currency_code` en
`fiscal_year_start_month` als maandindex vanaf nul (`0` is januari, dus het
boekjaar eindigt op de laatste dag van de maand vóór die index). Lees ze aan het
begin van de afsluiting als de bedrijfscontext ze niet heeft, en gebruik ze
voor elk bedrag, de drempels, en of stap 9 `/tax-prep` aanbiedt. De regel staat
in `../../../shared/currency-and-locale.md`.

---

## Als Zoho Books niet gekoppeld is

Neem deze route alleen als geen enkele Zoho Books-ingang werkt. Een niet
geautoriseerde `mkb:zoho-books` naast een werkende eigen Zoho Books-koppeling
van de ondernemer betekent dat Zoho Books gekoppeld is: roep de ingang van de
ondernemer aan (`../../../shared/connector-neutrality.md`, "Eén koppeling, twee
registraties").

Vraag om **drie exports**: het rapport **Profit and Loss**, het rapport
**Account Transactions** (alle rekeningen, de maand) en het
**rekeningafschrift** van de bank. Het aantal niet gecategoriseerde regels komt
uit het scherm Banking; vraag het als vierde punt of zeg in het pakket dat het
niet beschikbaar was.

---

## Pagina's en grenzen

`per_page` gaat bij verkoopfacturen tot 200; de standaard is 10. Stel het in,
en blader op `has_more_page`. Totalen haal je goedkoper op met
`response_option=3` (alleen aantal en totalen) dan door elk document op te
vragen.
