> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# QuickBooks: naslag voor de aansluiting

**QuickBooks heeft geen koppeling in deze plugin.** Dit bestand blijft staan
voor een ondernemer die QuickBooks gebruikt en de gegevens aanlevert als
export, of die een koppeling heeft gemaakt via `build-connector`. Veldnamen
hieronder zijn die van de QuickBooks-API en -exports; controleer ze tegen wat
de ondernemer echt aanlevert. De rapportnamen staan in het Engels, zoals ze in
QuickBooks heten.

## Rapporten om op te halen

### Winst-en-verliesrekening (Profit and Loss)

Gebruik het rapport **Profit and Loss**:
- Periode: eerste tot en met laatste dag van de maand
- Methode: **Accrual** (op factuurbasis), tenzij de ondernemer zegt dat hij op
  kasbasis werkt
- Alle rekeningen meenemen

Velden die verderop worden gebruikt:
| Veld | Toelichting |
|---|---|
| `TotalRevenue` | Omzet |
| `GrossProfit` | Omzet min inkoopwaarde van de omzet |
| `GrossProfitMargin` | Bereken als GrossProfit / TotalRevenue |
| `NetIncome` | Nettoresultaat |
| `TotalExpenses` | Subtotaal bedrijfskosten |

### Mutaties

Haal het rapport **Transaction List by Date** of iets vergelijkbaars op voor
de maand. Dit zijn de regels waarmee je niet gecategoriseerde posten meldt en
dubbele boekingen zoekt.

Velden:
| Veld | Toelichting |
|---|---|
| `TxnDate` | Transactiedatum (niet de boekdatum) |
| `TxnType` | Invoice, Payment, Expense, Deposit, enzovoort |
| `Amount` | Positief is inkomsten, negatief is uitgaven in de meeste exports |
| `AccountRef.name` | De grootboekrekening |
| `EntityRef.name` | Naam van leverancier of klant |
| `Memo` | Vrije omschrijving |
| `AttachmentCount` | Groter dan 0 betekent dat er een bon is bijgevoegd |

## Niet gecategoriseerde transacties herkennen

Markeer een transactie als niet gecategoriseerd als `AccountRef.name` een van
deze is:
- "Uncategorized Income"
- "Uncategorized Expense"
- "Uncategorized Asset"
- leeg
- "Ask My Accountant" (de ingebouwde "weet ik niet"-categorie van QuickBooks)

## Pagina's

De API geeft maximaal 1.000 regels per aanvraag. Bij veel transacties blader
je met de parameters `startPosition` en `maxResults`. Vraag per 500 regels op
om ruim onder de grens te blijven.

## Gewone problemen in de gegevens

**Gesplitste transacties**: één aankoop die over meerdere categorieën is
verdeeld, verschijnt als meerdere regels met dezelfde datum en leverancier en
verschillende bedragen. Dat zijn GEEN dubbele. Groepeer regels op `TxnID`
voordat je dubbele zoekt: regels met hetzelfde ID zijn delen van één
transactie.

**Bankkoppeling tegenover handmatige boekingen**: transacties uit de
bankkoppeling hebben vaak een notitie als "bank feed". Handmatige boekingen
hebben vaak geen omschrijving. Geen van beide is op zich een probleem, maar
het helpt verklaren waarom een transactie geen bon heeft.

**PayPal-transacties al in QuickBooks**: heeft de ondernemer de automatische
synchronisatie met PayPal aan staan, dan staan PayPal-transacties al in de
mutaties. Tel ze bij de aansluiting (stap 3) niet dubbel. Kijk of de
bijschrijvingen "PayPal" in de rekening of omschrijving hebben voordat je
vergelijkt.

**Aanbetalingen**: een aanbetaling van een klant is pas omzet als het werk is
geleverd. Werkt de ondernemer op kasbasis, dan maakt het onderscheid minder
uit, maar meld grote transacties van het type Deposit zonder bijbehorende
factuur zodat hij ervan weet.
