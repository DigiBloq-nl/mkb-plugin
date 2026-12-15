---
name: cash-flow-snapshot
description: >
  Leest debiteuren en crediteuren, het betaalgedrag uit het verleden en de
  bekende vaste lasten uit het boekhoudpakket (Digibloq, Moneybird, Xero of
  Zoho Books; e-Boekhouden en Exact Online via een export of
  build-connector), uit PayPal, Shopify of Stripe, of uit een geüploade CSV,
  en maakt een kasprognose voor 30, 60 en 90 dagen met een bandbreedte in
  procenten en risico's bij naam. Levert een korte samenvatting in de chat en
  een XLSX om te downloaden. Gebruik dit als de ondernemer vraagt "hoe staat
  mijn kas ervoor", "kan ik de lonen betalen", "hoe lang kan ik nog vooruit",
  "maak een liquiditeitsprognose" of "ik kom krap te zitten". Valt terug op
  een CSV-upload als er geen koppeling werkt.
compatibility: "Vereist een of meer van: een boekhoudkoppeling (Digibloq, Moneybird, Xero, Zoho Books), PayPal, Shopify, Stripe, of een bestandsupload (CSV als terugval). Uitvoer gebruikt de xlsx-skill."
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Kasprognose

Maakt een kasprognose voor 30, 60 en 90 dagen met een bandbreedte in procenten
en risico's bij naam. Levert twee delen: een beknopte samenvatting in de chat
en een XLSX-werkmap om te downloaden.

**Snel starten**

> "Kan ik volgende maand de lonen betalen?"

Claude haalt het huidige banksaldo, de debiteuren en crediteuren en de vaste
lasten uit de gekoppelde bronnen, berekent de verwachte ontvangsten en
uitgaven over 30, 60 en 90 dagen, legt er een bandbreedte omheen op basis van
het wisselende betaalgedrag van elke klant, en noemt de risico's bij naam.

---

## Werkwijze

### Stap 1: bepaal welke bronnen er zijn

Kijk welke koppelingen werken. Haal uit elke werkende koppeling op, in één
keer:

1. Het boekhoudpakket (Digibloq, Moneybird, Xero of Zoho Books, wat er
   gekoppeld is) voor de ouderdomsanalyse van debiteuren, de crediteuren, de
   vaste lasten en het kassaldo. e-Boekhouden en Exact Online hebben geen
   koppeling in deze plugin; die komen binnen als CSV-export of via
   `build-connector`. Boekhoudpakketten zijn gelijkwaardig
   (`../../shared/connector-neutrality.md`); zijn er twee gekoppeld, vraag
   dan welke de bron van waarheid is en neem de totalen alleen daaruit
2. PayPal: transactiegeschiedenis en het moment van uitbetaling
3. Stripe: betalingen en uitbetalingen
4. Shopify: bestellingen (`list-orders`) als ontvangsten, plus het moment van
   uitbetaling. Shopify alleen is genoeg om te draaien: voor een webshop is
   het vaak de grootste geldstroom. Het lezen van uitbetalingen kan mislukken
   omdat de rechten van de koppeling Shopify Payments niet dekken. Vraag de
   ondernemer dan naar zijn uitbetalingsschema en reken daarmee; leid nooit
   zelf een vertraging af (`reference/v2_sources.md`)
5. Andere betaalproviders (zoals Mollie) of de bank: via een CSV-export of
   `build-connector`
6. CSV-upload: als er geen koppeling is

Werkt er geen koppeling en is er geen bestand bijgevoegd, vraag de ondernemer
dan een bron te koppelen of een CSV te uploaden (inkomsten en uitgaven in een
tabel, elke redelijke vorm). Noteer in de uitvoer welke bronnen zijn gebruikt;
dat bepaalt hoe breed de bandbreedte is.

**Stel altijd het beginsaldo vast.** "Kan ik de lonen betalen" is een vraag
over het saldo, niet over het verschil. Haal het op in stap 2, of vraag:
"Wat staat er nu op de zakelijke rekening, en per welke datum?" **Neem nooit
een saldo aan.** Weet niemand het, zet dan boven de uitvoer "geen beginsaldo,
alleen de verandering" en laat het saldo weg uit de risico's.

### Stap 2: haal de gegevens op

**Uit het boekhoudpakket:**
- Balans: saldi van bank en kas met de peildatum; dat is het beginsaldo
- Ouderdomsanalyse debiteuren: klantnaam, factuurbedrag, factuurdatum,
  vervaldatum, aantal dagen open
- Crediteuren: leverancier, verschuldigd bedrag, vervaldatum
- Terugkerende vaste lasten: huur, lonen, abonnementen (zoek naar terugkerende
  boekingen)
- Btw: het verwachte te betalen bedrag van het lopende btw-tijdvak, zoals het
  in de administratie staat, met de datum waarop het betaald moet zijn. Reken
  het niet zelf uit en noem geen datum die niet uit
  `../../shared/nl-fiscaal-kader.md` of de administratie komt

**Lonen:**
- Datum en verwacht bedrag van de volgende loonrun, en het vaste ritme. Een
  salarispakket (zoals Loket of Nmbrs) heeft geen koppeling in deze plugin;
  haal het uit een export van de salarisadministratie, via `build-connector`,
  of vraag het de ondernemer. Dat zijn de echte cijfers voor de grootste vaste
  last, in plaats van lonen af te leiden uit terugkerende boekingen. Spreken
  salarisadministratie en boekhoudpakket elkaar tegen over de lonen, vertrouw
  dan de salarisadministratie voor datum en bedrag en zeg dat in de uitvoer.
  Reken nooit zelf loon of loonheffing uit

**Uit PayPal, Shopify of Stripe:**
- Uitbetalingsgeschiedenis: transactiedatum, bedrag, uitbetalingsdatum
- Gebruik de vertraging tussen transactie en uitbetaling om per bron de
  gemiddelde vertraging en de spreiding te berekenen

**Uit een CSV-upload:**
- Lees als tabel met inkomsten en uitgaven
- Nodige kolommen (namen mogen afwijken): datum, bedrag, soort (inkomst of
  uitgave), omschrijving
- Zijn de kolommen niet eenduidig, toon dan de kopregel en vraag de
  ondernemer de koppeling te bevestigen

### Stap 3: bereken het betaalgedrag uit het verleden

Bereken voor elke debiteur (of elke inkomstenbron in de CSV):
- **Gemiddelde betaalvertraging**: gemiddeld aantal dagen van factuur- of
  transactiedatum tot ontvangst
- **Spreiding**: standaardafwijking van de betaalvertraging over de laatste 6
  tot 12 betalingen
- Gebruik de spreiding voor de breedte van de bandbreedte (zie stap 4)

Zijn er minder dan 3 betalingen van een klant, gebruik dan het gemiddelde van
alle klanten als puntschatting en standaard een bandbreedte van ±30%. Draai je
op CSV-gegevens met genoeg geschiedenis (3 of meer betalingen per bron),
bereken de bandbreedte dan uit de echte spreiding en neem geen ±30% aan.

### Stap 4: bouw de prognose voor 30, 60 en 90 dagen

Maak drie periodes: 0 tot 30 dagen, 31 tot 60 dagen, 61 tot 90 dagen.

Bereken per periode:

| Regel | Methode |
|---|---|
| Verwachte ontvangsten | Debiteuren die in de periode vervallen, verschoven met de gemiddelde betaalvertraging |
| Verwachte uitgaven | Crediteuren die in de periode vervallen + vaste lasten in de periode + btw die in de periode betaald moet worden |
| Netto kaspositie | Ontvangsten min uitgaven |
| Bandbreedte | ± gewogen gemiddelde spreiding als percentage van de verwachte ontvangsten |

Formule voor de bandbreedte:
```
band_pct = weighted_avg_stddev_days / avg_payment_lag_days
low  = net_cash × (1 − band_pct)
high = net_cash × (1 + band_pct)
```

Rond band_pct af op één decimaal. Maximaal ±50%: een grotere spreiding betekent
dat de gegevens te dun zijn om mee te rekenen; meld dat dan als risico (zie
stap 5).

### Stap 5: noem de risico's bij naam

Zoek naar situaties die de lage schatting negatief maken of een kastekort
veroorzaken. Geef per risico één regel:

- **Late betaler:** "Klant X betaalt gemiddeld 18 dagen te laat; daardoor
  schuift zijn factuur van € 8.400 van de 30-dagenperiode naar dag 48."
- **Krap bij de lonen:** "De lonen (€ 22.000) gaan eraf op 25 april.
  Beginsaldo € 31.000 op 1 april, plus ontvangsten, min uitgaven, geeft in de
  lage schatting € 19.200 op 24 april. Risico op tekort: € 2.800." Vereist
  een saldo uit een bron.
- **Dunne gegevens:** "Maar 2 betalingen bekend van klant Y; bandbreedte
  standaard op ±30%."
- **Geen koppeling:** "Alleen CSV-gegevens; geen actuele crediteuren of vaste
  lasten. De bandbreedte is breder dan normaal."

Beperk je tot de 5 zwaarste risico's (grootste bedrag eerst).

### Stap 6: lever de uitvoer

**Samenvatting in de chat** (altijd). Gebruik een markdowntabel voor de
prognose, geen codeblok: de chat toont markdowntabellen netjes, een codeblok
verschijnt als kale tekst in vaste breedte. Vorm:

- Titelregel: Kasprognose, <periode>
- Bron(nen): <gebruikte koppelingen>
- Beginsaldo: € X.XXX per <datum> (of: niet bekend, alleen de verandering)

Daarna de prognose als markdowntabel, met bedragen in de valuta van het bedrijf
en de Nederlandse notatie (`../../shared/currency-and-locale.md`):

| Periode | Verwacht | Laag | Hoog |
|---|---|---|---|
| Netto 30 dagen | € X.XXX | € X.XXX | € X.XXX |
| Netto 60 dagen | € X.XXX | € X.XXX | € X.XXX |
| Netto 90 dagen | € X.XXX | € X.XXX | € X.XXX |

Daarna de risico's als korte opsomming onder "Risico's gemeld: <aantal>".

**XLSX-werkmap** (altijd): lees eerst `xlsx/SKILL.md` en maak dan drie
tabbladen, met de getalnotatie `€ #.##0,00`:

1. **Samenvatting**: de prognosetabel voor 30, 60 en 90 dagen met
   bandbreedtes. Toon onder elke periode de losse transacties die de
   ontvangsten (groen) en uitgaven (rood) vormen. Zo zijn de schattingen te
   controleren zonder het tabblad te verlaten.

2. **Detail**: alle transacties per periode, op datum gesorteerd binnen elke
   groep. Neem een lopende nettokolom op (opgetelde ontvangsten min uitgaven
   binnen de periode) en onderaan elke periode een subtotaal met totale
   ontvangsten, totale uitgaven en netto. Zet transacties uit het verleden
   grijs in een apart deel onderaan, ter naslag. Zorg dat alle drie de
   periodes regels hebben, ook als er een leeg is: toon dan een regel "Geen
   transacties in deze periode".

3. **Risico's**: de gemelde risico's met het bedrag en de periode waarin ze
   vallen.

Sla op als `cash-flow-snapshot-[JJJJ-MM-DD].xlsx`.

**De prognosepagina** (altijd, naast de samenvatting in de chat, nooit in
plaats daarvan), in de vorm die de ondernemer heeft vastgelegd; maak nooit
standaard een markdownbestand. Kijk naar `Output preference` in het blok
`## Business context` (gedeelde stijlregel, `../../shared/artifact-style.md`):

- **Visuele pagina (standaard):** toon de volledige prognose als HTML-pagina
  in de huisstijl. De nettobedragen voor 30, 60 en 90 dagen zijn kerncijfers
  met de bandbreedte als toelichting; de transacties staan in een tabel met
  rechts uitgelijnde tabelcijfers; elk risico krijgt een statuslabel (kritiek
  bij een verwacht tekort, waarschuwing bij een late betaler of dunne
  gegevens); bronnen en beginsaldo staan in een klein kopblok.
- **Voorkeur docx, md, notion of canva:** lever dezelfde inhoud in die vorm:
  een DOCX- of markdownbestand, een Notion-pagina via de koppeling (met een
  genoemde bestemming, nooit iets overschrijven), of een Canva-document via de
  Canva-koppeling (elke run een nieuw ontwerp, met de datum in de naam;
  tabellen worden lijsten). Val terug op de visuele pagina als Notion of Canva
  niet gekoppeld is, en zeg dat dat de reden is. De XLSX gaat altijd mee.
- **Beste voor de skill:** gebruik de visuele pagina. Een prognose lees je in
  één oogopslag en draai je vaak opnieuw.

---

## Na de run

Eén regel over wat er net is gebeurd: de prognose staat en de risico's zijn
benoemd. Bied daarna de meest relevante volgende stap aan, plus hooguit twee
andere in de buurt:

- Als het krap wordt bij de lonen: "kan ik de lonen betalen" draait
  `/plan-payroll`.
- "Wie moet mij nog betalen?" draait `invoice-chase` om ontvangsten naar
  voren te halen.
- "Sluit de maand af" draait `/close-month`, zodat de volgende prognose op
  schone boeken draait.

Hooguit drie aanbiedingen, en herhaal nooit een aanbod dat de ondernemer deze
sessie al heeft afgeslagen.

## Goedkeuringsmomenten

Deze skill leest alleen; er is geen goedkeuringsmoment vóór het maken van de
prognose.

Herinner de ondernemer na het leveren:
> "Deze prognose is gebaseerd op [genoemde bronnen]. Het is geen financieel of
> fiscaal advies; controleer het met je boekhouder of accountant voordat je
> beslissingen over financiering neemt."

---

## Meer bronnen, en een vast ritme

Lees `reference/v2_sources.md` voor het volledige overzicht:

- **Shopify**: het moment waarop betalingen binnenkomen, voor een webshop vaak
  de grootste geldstroom, met een vertraging die het waard is om mee te
  rekenen
- **Digibloq, Moneybird, Xero en Zoho Books**: het boekhoudpakket als bron
  van waarheid: openstaande debiteuren, crediteuren, banksaldi, en de valuta
  en het boekjaar van de administratie
- **e-Boekhouden en Exact Online**: dezelfde gegevens via een export of
  `build-connector`
- **Kaartuitgaven die nog niet zijn geboekt**: de meest voorkomende reden dat
  een prognose stilletjes te rooskleurig is. Uit het creditcardafschrift of
  een kaart- of declaratiesysteem via export of `build-connector`
- **Het banksaldo zelf**: een rekeningafschrift of export van de bank geeft
  een beginsaldo uit een bron in plaats van een getal dat de ondernemer moest
  onthouden

Aan de rekenwijze van de prognose verandert niets. Dit zijn extra bronnen in
hetzelfde model.

### Op een vast ritme

Deze skill kan worden ingepland. De maandelijkse stand is een kaswaarschuwing
vlak voor de maandwisseling.

Bied het één keer aan, na een prognose waar de ondernemer iets aan had:

```
Wil je dit elke maand, een paar dagen voor het einde van de maand? Dan heb je
er het meest aan, en het is dezelfde prognose die je net kreeg.
```

Inplannen is een eigenschap van deze skill. Er is geen aparte opdracht voor.

**Samenvattingsvelden van een boekhoudpakket kunnen liegen.** Lees
`../../shared/boekhoudpakket-valkuilen.md` voordat je een totaal uit een
samenvatting noemt: een crediteurensamenvatting kan creditnota's in de
kolommen verrekenen en een negatief vervallen bedrag tonen, en een
samenvatting van de winst-en-verliesrekening kan nul kosten melden terwijl de
regels echte kosten bevatten. Tel de regels zelf op, of gebruik de
detailopvraging.

## Referentiebestanden

| Bestand | Laden wanneer |
|---|---|
| `reference/gotchas.md` | Als een koppeling onverwachte gegevens teruggeeft of de spreiding extreem is |
| `reference/v2_sources.md` | Bij meer dan één bron, of als een bron iets niet kan leveren |
| `reference/examples/worked-example.md` | Als je de vorm van de uitvoer wilt naleggen voor een nieuw soort gegevens |

## Een tool gebruiken die hier niet staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de
ondernemer deze stroom laten lopen via een tool die niet gekoppeld is of hier
niet staat (bijvoorbeeld e-Boekhouden, Exact Online, Mollie of de eigen bank),
bied dan `build-connector` aan. Die kijkt eerst in de koppelingenlijst en
koppelt anders via Zapier, nooit met zelfgebouwde code tegen een kale API.
Zodra de koppeling er is, doet de tool mee als elke andere optionele
koppeling, achter dezelfde goedkeuringsmomenten.
