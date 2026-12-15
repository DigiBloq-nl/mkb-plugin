---
name: month-end-prep
description: >
  Sluit de administratie (Digibloq, Moneybird, Xero of Zoho Books;
  e-Boekhouden en Exact Online via een export of build-connector) aan met de
  uitbetalingen van PayPal, Shopify en Stripe, meldt transacties die aandacht
  nodig hebben, vermoedelijke dubbele boekingen en ontbrekende bonnen, schrijft
  daarna een toelichting in gewone taal bij de winst-en-verliesrekening en
  maakt een afsluitpakket (xlsx plus een pdf van één pagina). Dit is de eerste
  schakel van de opdracht /close-month; een verzoek om de maand of de boeken af
  te sluiten gaat daarheen, en die opdracht draait deze skill voordat hij de
  prognose ververst en het pakket verspreidt. Gebruik deze skill alleen
  rechtstreeks als de ondernemer alleen de aansluiting wil, zonder nieuwe
  prognose en zonder verspreiding: "alleen aansluiten, geen pakket", "wat
  ontbreekt er in de boeken", "zoek de dubbele boekingen en ontbrekende bonnen"
  of "schrijf de toelichting bij de cijfers van deze maand".
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Maandafsluiting voorbereiden

## Snel starten

Koppel je boekhoudpakket en minstens één betaalprovider, en zeg "laten we de
maand afsluiten". Claude loopt de afvinklijst stap voor stap met je door en
wacht bij elk goedkeuringsmoment op jouw inbreng voordat hij verdergaat.

Elk gekoppeld boekhoudpakket kan de afsluiting draaien. Voor Xero en Zoho Books
is er een referentiebestand met wat je leest en wat hun signaal "heeft
aandacht nodig" is: [reference/xero-reconcile.md](reference/xero-reconcile.md)
en [reference/zoho-books-reconcile.md](reference/zoho-books-reconcile.md).
Digibloq en Moneybird volgen dezelfde stappen; neem toolnamen en velden over
uit de toollijst van de gekoppelde server, niet uit je geheugen
(`../../shared/connector-call-shapes.md`). e-Boekhouden, Exact Online en
QuickBooks hebben geen koppeling in deze plugin; daarvoor geldt de exportroute
onder "Als een koppeling ontbreekt" (QuickBooks:
[reference/quickbooks-reconcile.md](reference/quickbooks-reconcile.md)).
Boekhoudpakketten zijn gelijkwaardig (`../../shared/connector-neutrality.md`):
zijn er twee gekoppeld, vraag dan in welk pakket de boeken staan die worden
afgesloten, lees het andere alleen voor wat alleen daar staat, en tel nooit
een getal uit beide bij elkaar op.

Elk bedrag staat in de valuta van het bedrijf
(`../../shared/currency-and-locale.md`). De drempels hieronder (0,50, 0,01 en
25) zijn in die valuta.

Ontbreekt een koppeling, dan vraagt Claude om een CSV-export; hij slaat geen
stap stilletjes over.

## Werkwijze

Werk deze stappen in volgorde af. Elke stap heeft een eindtoestand; ga niet
door tot de huidige stap is afgerond.

### Stap 1: spreek de maand af

Vraag welke maand moet worden afgesloten. Neem de vorige kalendermaand als de
ondernemer niets zegt. Bevestig voordat je gegevens ophaalt.

### Stap 2: haal de winst-en-verliesrekening en de mutaties op

Haal op:
- De winst-en-verliesrekening voor de maand (omzet, inkoopwaarde van de omzet,
  brutomarge, bedrijfskosten, nettoresultaat)
- De mutaties, zoals het referentiebestand van het pakket ze definieert.
  Xero: inkoopfacturen, verkoopfacturen en de wachtrij met bankmutaties, met
  die afbakening vermeld in het pakket. Zoho Books: verkoopfacturen, uitgaven
  en inkooporders, waarbij de winst-en-verliesrekening zelf uit een export
  komt omdat de koppeling geen rapporten levert. Digibloq en Moneybird: de
  boekingen, facturen en bankmutaties van de maand, voor zover de koppeling ze
  aanbiedt; zeg in het pakket welke delen er zijn gebruikt.

Meld meteen, met het eigen signaal "heeft aandacht nodig" van het pakket:
- **Xero**: bankregels die aan het einde van de maand nog niet zijn
  afgeletterd
- **Zoho Books**: het getal `uncategorized_transactions` per bankrekening
- **Digibloq, Moneybird en andere pakketten**: bankmutaties die nog niet zijn
  verwerkt of gekoppeld, en boekingen op een tussenrekening of een rekening
  als "Nog te verdelen" of "Vraagposten". Geeft de koppeling dat niet, vraag
  de ondernemer dan om het aantal uit het bankscherm, of zeg in het pakket
  dat het niet beschikbaar was

Noem het aantal ("14 transacties hebben aandacht nodig") en zet ze in een
lijst die de ondernemer in het boekhoudpakket afhandelt voordat je verdergaat.
Ga niet door met openstaande posten, tenzij de ondernemer uitdrukkelijk zegt
"sla voorlopig over".

Zie [reference/xero-reconcile.md](reference/xero-reconcile.md) en
[reference/zoho-books-reconcile.md](reference/zoho-books-reconcile.md) voor
velden en API-opmerkingen.

### Stap 3: haal de uitbetalingen van betaalproviders op

Haal uitbetalingsrapporten op van PayPal, Stripe of Shopify (wat er gekoppeld
is) voor dezelfde kalendermaand. Mollie en andere providers hebben geen
koppeling in deze plugin; vraag daarvoor een CSV-export van de uitbetalingen,
met de kolom voor kosten.

**Kijk eerst naar de bankmutaties.** Als een betaalprovider uitbetaalt op de
bankrekening en de bank in het pakket wordt ingelezen, is de uitbetaling al
een regel in de administratie, en is de vraag of hij is gekoppeld. Zoek niet
verwerkte bankregels met de naam van een betaalprovider en zet ze per
provider in de lijst met acties, voordat je een CSV-vergelijking doet. Dat
geldt voor elk pakket met ingelezen bankmutaties en een status
"verwerkt" (bij Xero de gewone situatie; bij Digibloq en Moneybird als de
koppeling de bankmutaties met status geeft). Zoho Books toont saldi maar geen
lijst met bankmutaties, dus een afsluiting in Zoho Books gaat meteen naar de
CSV-vergelijking hieronder.

**Vergelijk netto met netto, anders lijkt elke regel fout.** De administratie
boekt de netto storting op de bank; het rapport van de provider toont de
bruto verkoop. Vergelijk je die rechtstreeks, dan toont elke regel een
verschil ter grootte van de kosten. Gebruik de **netto uitbetaling** van de
provider (bruto min kosten); zie [reference/gotchas.md](reference/gotchas.md).

Leg elke uitbetaling naast de bijbehorende bijschrijving in de administratie:
- **Klopt**: bedrag en datum komen overeen binnen 2 dagen, markeer als
  aangesloten
- **Verschil kleiner dan 0,50**: afronding of kosten; noteren, niet melden
- **Verschil van 0,50 of meer**: melden met het verschil
- **Uitbetaling bestaat, geen bijschrijving in de administratie**: melden als
  "ontbreekt in de administratie"
- **Bijschrijving in de administratie, geen uitbetaling**: melden als
  "bijschrijving niet in gegevens van de provider"

Zie [reference/paypal-settlements.md](reference/paypal-settlements.md) voor de
velden van uitbetalingsrapporten (PayPal, Stripe, andere providers via
export) en [reference/v2_sources.md](reference/v2_sources.md) voor Shopify.

### Stap 4: zoek vermoedelijke dubbele boekingen

Zoek in de mutaties naar waarschijnlijk dubbele afschrijvingen of
bijschrijvingen. Markeer een transactie als vermoedelijk dubbel als **alle
drie** overeenkomen:
- Hetzelfde bedrag (binnen 0,01)
- Dezelfde leverancier of klant
- Geboekt binnen 5 kalenderdagen van elkaar

Zoek in wat het pakket echt bevat. Bij een lijst met boekregels groepeer je
eerst gesplitste regels per transactie. In Xero levert een inkoopfactuur die
twee keer is ingevoerd twee onbetaalde documenten op en geen bankregel, dus
zoek je in inkoop- en verkoopfacturen (zelfde contact, zelfde totaal, binnen 5
dagen, beide onbetaald of een betaald binnen de periode) in plaats van in
bankregels; de uitwerking staat in
[reference/xero-reconcile.md](reference/xero-reconcile.md). Zoho Books werkt
net zo: zoek in verkoopfacturen en uitgaven als documenten
([reference/zoho-books-reconcile.md](reference/zoho-books-reconcile.md)).
Digibloq en Moneybird: zoek in de inkoop- en verkoopfacturen als documenten,
en daarnaast in de bankmutaties.

Leg de gemarkeerde paren voor aan de ondernemer. Hij beslist of elk paar
terecht is (bijvoorbeeld een wekelijks abonnement) of een echte dubbele die
moet worden teruggedraaid.

**De periode van 5 dagen is een filter, geen garantie.** Hij vangt dezelfde
afschrijving die twee keer is ingevoerd, zonder de ondernemer te bedelven
onder wekelijkse facturen, maar een echte dubbele betaling met drie weken
ertussen glipt erdoor. Zeg waarop is gezocht ("herhalingen binnen 5 dagen"),
en maak de periode breder voor een leverancier die de ondernemer niet
vertrouwt, in plaats van te zeggen dat alles schoon is.

Zie [reference/gotchas.md](reference/gotchas.md) voor gewone vals-positieve
patronen en hoe je ze herkent.

### Stap 5: bonnen controleren

Kijk eerst in het boekhoudpakket: een bijlage bij de transactie telt als bon
aanwezig (`has_attachments` in Xero, alleen teruggegeven met
`include_line_items=true`; `has_attachment` bij verkoopfacturen en uitgaven in
Zoho Books; bij Digibloq en Moneybird het veld dat de koppeling ervoor geeft).
Is de koppeling met de computer (Desktop) beschikbaar, zoek dan daarna in de
map met bonnen (vraag het pad; standaard `~/Documents/Bonnen`) naar de
gekozen maand.

Voor elke uitgave boven 25 zonder bijgevoegd document:
- Zoek een passend bonbestand (bedrag ± 0,50 en datum binnen 3 dagen)
- **Gevonden**: noteer als "bon aanwezig"
- **Niet gevonden**: meld als "bon ontbreekt"

Zet de ontbrekende bonnen in een lijst. De ondernemer kan het bestand
aanleveren of de post markeren als "geen bon nodig" (bijvoorbeeld een
automatische incasso zonder bon). Bonnen en facturen horen bij de
administratie die moet worden bewaard (`../../shared/nl-fiscaal-kader.md`).

Is de koppeling met de computer niet beschikbaar, vraag de ondernemer dan te
bevestigen van welke uitgaven hij bonnen heeft; sla deze stap niet stilletjes
over.

### Stap 5a: lonen controleren

Draait alleen als er totalen uit de salarisadministratie zijn: een export of
loonjournaalpost van het salarispakket (zoals Loket of Nmbrs, die geen
koppeling in deze plugin hebben; via export of `build-connector`) of van de
accountant. Anders sla je de stap over en zeg je dat het pakket geen
looncontrole bevat.

Neem op wat er in de maand echt is verloond, alleen totalen, zoals ze in de
export of de loonjournaalpost staan: brutoloon, de af te dragen loonheffingen,
werkgeverslasten en nettoloon, en het aantal loonruns. Bereken geen loon en
geen loonheffing zelf (`../../shared/nl-fiscaal-kader.md`).

Leg ze naast de administratie: de loonkosten in de export moeten terugkomen
als de loonkostenregels van de maand. Een verschil boven 0,50 is een
aansluitpost, meestal een loonrun die in de verkeerde maand is geboekt, of een
loonjournaalpost die nog niet is geboekt.

**Alleen totalen, nooit personen.** Het pakket bevat de totalen van de maand
en het aantal loonruns. Geen naam, uurloon of bedrag per medewerker gaat het
pakket in; dat zijn loongegevens, en die horen bij `payroll-prep`. Zie
[reference/v2_sources.md](reference/v2_sources.md) voor de velden.

### Stap 6: goedkeuring van de ondernemer

Laat eerst een samenvatting zien:

```
Heeft aandacht nodig (niet gecategoriseerd of niet verwerkt):  X van X opgelost
Verschillen bij uitbetalingen:                                 X gemeld, X opgelost
Vermoedelijke dubbele:                                         X gemeld, X afgehandeld
Ontbrekende bonnen:                                            X open
Looncontrole:                                                  klopt / verschil X / geen loongegevens
```

Vraag: "Zal ik de toelichting bij de cijfers schrijven en het afsluitpakket
maken?"

**Ga niet door naar stap 7 en 8 zonder uitdrukkelijke bevestiging.**

### Stap 7: schrijf de toelichting bij de winst-en-verliesrekening

Schrijf een samenvatting van de maand in gewone taal: het soort tekst dat een
ondernemer met zijn partner of boekhouder deelt, geen memo voor een
financieel directeur. Mik op 150 tot 250 woorden.

Opbouw:
1. **Kop**: één zin. "Maart sloot af op € 12.400 netto, 6% hoger dan
   februari."
2. **Omzet**: wat het getal dreef; noem producten, diensten of klanten als de
   gegevens een concentratie laten zien.
3. **Brutomarge**: of die gelijk bleef, steeg of daalde, en de belangrijkste
   reden.
4. **Belangrijkste kosten**: elke regel die meer dan 10% veranderde ten
   opzichte van vorige maand of buiten de normale bandbreedte valt; één zin
   per regel.
5. **Onderste regel**: nettoresultaat tegenover vorige maand; vraag of er een
   doel is om mee te vergelijken.
6. **Om op te letten**: 1 tot 3 dingen om volgende maand in de gaten te houden.

Vermijd vakjargon; leg alles uit wat geen gewone taal is.

Zie [reference/examples/pl-narrative.md](reference/examples/pl-narrative.md)
voor een uitgewerkt voorbeeld.

### Stap 8: maak het afsluitpakket

Maak twee bestanden:

**`close-packet-[JJJJ-MM].xlsx`**: drie tabbladen, vier als er
loongegevens zijn:
- `Winst en verlies`: de winst-en-verliesrekening uit het pakket, opgemaakt
- `Aansluiting`: aangesloten en gemelde transacties naast elkaar
- `Acties`: alle openstaande meldingen (niet gecategoriseerd, ontbrekende
  bonnen, enzovoort)
- `Lonen`: de totalen uit stap 5a naast de loonkosten in de administratie, met
  het verschil

**`close-packet-[JJJJ-MM]-summary.pdf`**: één pagina:
- Maand en bedrijfsnaam bovenaan
- Kerncijfers (omzet, brutomarge in %, nettoresultaat)
- De toelichting uit stap 7
- Aantal openstaande acties, als die er zijn

Sla beide op het bureaublad op (of in een pad dat de ondernemer opgeeft).
Bevestig waar de bestanden staan.

Zie [reference/close-packet-format.md](reference/close-packet-format.md) voor
kolommen en de opmaak van de pdf.

Lever de afsluiting ook als pagina, in de vorm die de ondernemer heeft
vastgelegd; maak nooit standaard een markdownbestand. Kijk naar
`Output preference` in het blok `## Business context` (gedeelde stijlregel,
`../../shared/artifact-style.md`):

- **Visuele pagina (standaard):** toon de afsluiting als HTML-pagina in de
  huisstijl, als aanvulling op de samenvatting in de chat en de bestanden,
  nooit als vervanging. Omzet, brutomarge in procenten en nettoresultaat zijn
  kerncijfers met de verandering ten opzichte van vorige maand als
  toelichting; de uitkomsten van de aansluiting staan in een tabel met
  tabelcijfers; elke melding krijgt een statuslabel (goed bij aangesloten,
  waarschuwing bij ontbrekende bonnen en niet gecategoriseerde posten, kritiek
  bij niet opgeloste gaten bij uitbetalingen en dubbele boekingen); de
  toelichting en de afvinklijst met open punten krijgen elk een eigen blok.
- **Voorkeur docx, md, notion of canva:** lever dezelfde inhoud in die vorm:
  een DOCX- of markdownbestand, een Notion-pagina via de koppeling (met een
  genoemde bestemming, nooit iets overschrijven), of een Canva-document via de
  Canva-koppeling (elke run een nieuw ontwerp, met de datum in de naam;
  tabellen worden lijsten). Val terug op de visuele pagina als Notion of Canva
  niet gekoppeld is, en zeg dat dat de reden is. De xlsx en de pdf van het
  pakket houden hun vorm.
- **Beste voor de skill:** gebruik de visuele pagina. De afsluiting wordt op
  het scherm bekeken voordat het pakket naar de boekhouder of accountant gaat.

### Stap 9: na de afsluiting

Zeg in één regel wat er is afgesloten en wat er nog openstaat. Bied daarna de
meest relevante volgende stap aan, plus hooguit twee andere in de buurt:

- "Kasprognose" draait `cash-flow-snapshot` op de net afgesloten cijfers.
- "Maak een rapport" draait `report-builder` om het pakket te publiceren en te
  verspreiden.
- "Btw of belastingen" draait `/tax-prep` als het einde van een btw-tijdvak of
  van het boekjaar in de buurt is. Alleen aanbieden als de bedrijfscontext
  `Country` NL zegt, omdat die keten is gebouwd voor de Nederlandse btw en de
  voorbereiding van IB of VPB.

Hooguit drie aanbiedingen. Herhaal nooit een aanbod dat de ondernemer deze
sessie al heeft afgeslagen.

## Goedkeuringsmomenten

- **Sluit nooit een maand aan waarvoor al aangifte is gedaan of die al is
  afgesloten in het pakket.** Bevestig dat de boeken nog open zijn voordat je
  gegevens ophaalt.
- **Draai nooit zelf een transactie terug en wijzig er nooit een in het
  boekhoudpakket.** Toon de meldingen; de ondernemer voert de wijzigingen in
  het pakket door.
- **Stop altijd bij stap 6** voordat je uitvoer maakt. Niet opgeloste
  meldingen moeten zijn erkend of uitdrukkelijk overgeslagen.
- **Neem nooit loon per persoon, BSN's of rekeningnummers op** in het
  afsluitpakket, verder dan de totalen van de loonjournaalpost
  (`../../shared/personal-data.md`).

## Als een koppeling ontbreekt

| Ontbrekende koppeling | Terugval |
|---|---|
| Digibloq of Moneybird | Vraag om **twee aparte exports**: de winst-en-verliesrekening en een overzicht van alle mutaties per grootboekrekening over de maand. Eén bestand bevat niet allebei. Vraag er het aantal niet verwerkte bankmutaties bij, of zeg in het pakket dat het niet beschikbaar was |
| e-Boekhouden of Exact Online | Geen koppeling in deze plugin. Vraag om **twee exports**: de winst-en-verliesrekening en de mutaties per grootboekrekening over de maand, plus het aantal nog niet verwerkte bankmutaties. Of bied `build-connector` aan |
| QuickBooks | Geen koppeling in deze plugin. Vraag om **twee aparte exports**: het rapport Profit and Loss en het rapport Transaction Detail by Account ([reference/quickbooks-reconcile.md](reference/quickbooks-reconcile.md)) |
| Xero | Vraag om **twee exports**: het rapport Profit and Loss en het rapport Account Transactions met alle rekeningen geselecteerd, plus het aantal niet afgeletterde regels uit het scherm voor bankaansluiting, dat in geen enkele export staat |
| Zoho Books | Ook als hij gekoppeld is: vraag de export van de **Profit and Loss** (geen rapporten via de koppeling) en een **rekeningafschrift van de bank** (geen bankmutaties via de koppeling); de mutaties en het aantal niet gecategoriseerde regels komen uit de koppeling. Niet gekoppeld: vraag er de export Account Transactions bij |
| Betaalprovider | Vraag om een CSV met uitbetalingen van de website van de provider. Die moet de kolom met kosten bevatten, niet alleen het bruto bedrag, anders kan de netto-met-netto-vergelijking in stap 3 niet |
| Betaalprovider gekoppeld maar geeft nul uitbetalingen voor de periode | Behandel het als een gat in de gegevens, niet als een schone nul. Zeg dat de koppeling niets teruggaf voor de maand, vraag om dezelfde CSV met uitbetalingen (met de kolom kosten), en noem het gat in het rapport in plaats van aan te sluiten tegen een lege set |
| Loongegevens (salarisadministratie) | Sla stap 5a over. Het pakket heeft geen tabblad Lonen en de samenvatting zegt "geen loongegevens"; de loonkostenregels uit de administratie staan nog steeds ongecontroleerd in de winst-en-verliesrekening |
| Desktop (bonnen) | Vraag de ondernemer per gemelde uitgave te bevestigen of er een bon is |

## Meer bronnen

Lees `reference/v2_sources.md` voor het overzicht:

- **Shopify**: aansluiting van uitbetalingen als volwaardige schakel.
  Bestellingen, uitbetalingen en kosten komen elk anders binnen, en het is een
  gewone bron van onverklaarde verschillen
- **Digibloq en Moneybird**: het boekhoudpakket als bron van waarheid, met
  facturen, boekingen en bankmutaties voor zover de koppeling ze aanbiedt
- **Xero**: een boekhoudpakket met een eigen vorm van mutaties (inkoopfacturen,
  verkoopfacturen, bankwachtrij) en een eigen signaal (niet afgeletterde
  bankregels); uitgewerkt in `reference/xero-reconcile.md`
- **Zoho Books**: een boekhoudpakket met documenten als mutaties
  (verkoopfacturen, uitgaven, inkooporders), banksaldi met een aantal niet
  gecategoriseerde regels als signaal, en geen rapporten of bankmutaties, dus
  de winst-en-verliesrekening en de vergelijking van uitbetalingen komen uit
  exports; uitgewerkt in `reference/zoho-books-reconcile.md`
- **e-Boekhouden en Exact Online**: via exports of `build-connector`
- **Kaart- en declaratiegegevens**: uit het creditcardafschrift of een
  declaratiesysteem via export of `build-connector`; dat dicht het gat tussen
  wat er is uitgegeven en wat er is geboekt
- **Salarisadministratie**: de loonruns die echt zijn gedraaid, als totalen
  per maand uit een export of loonjournaalpost, zodat stap 5a de loonkosten
  in de administratie vergelijkt met wat er is betaald in plaats van wat er
  was gepland. Alleen totalen; geen gegevens per persoon in het pakket

Dezelfde volgorde, hetzelfde pakket. Meer bronnen aangesloten.

**Samenvattingsvelden van een boekhoudpakket kunnen liegen.** Lees
`../../shared/boekhoudpakket-valkuilen.md` voordat je een totaal uit een
samenvatting noemt: een crediteurensamenvatting kan creditnota's in de
kolommen verrekenen en een negatief vervallen bedrag tonen, en een samenvatting
van de winst-en-verliesrekening kan nul kosten melden terwijl de regels echte
kosten bevatten. Tel de regels zelf op, of gebruik de detailopvraging.

## Referentiebestanden

- [reference/xero-reconcile.md](reference/xero-reconcile.md): wat de mutaties
  in Xero zijn, het signaal van niet afgeletterde regels, zoeken naar dubbele
  documenten, bijlagen
- [reference/zoho-books-reconcile.md](reference/zoho-books-reconcile.md): wat
  de mutaties in Zoho Books zijn, het signaal van niet gecategoriseerde
  regels, wat een export nodig heeft
- [reference/quickbooks-reconcile.md](reference/quickbooks-reconcile.md):
  QuickBooks via export of `build-connector` (geen koppeling in deze plugin)
- [reference/paypal-settlements.md](reference/paypal-settlements.md): opbouw
  van uitbetalingsrapporten voor PayPal, Stripe en andere providers via export
- [reference/close-packet-format.md](reference/close-packet-format.md):
  kolommen in de xlsx, opmaak van de pdf, bestandsnamen
- [reference/gotchas.md](reference/gotchas.md): vals-positieve dubbele,
  gesplitste transacties, randgevallen bij een halve maand
- [reference/examples/pl-narrative.md](reference/examples/pl-narrative.md):
  uitgewerkt voorbeeld van een toelichting

## Een tool gebruiken die hier niet staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de
ondernemer deze stroom laten lopen via een tool die niet gekoppeld is of hier
niet staat (bijvoorbeeld e-Boekhouden, Exact Online, Mollie of een
salarispakket), bied dan `build-connector` aan. Die kijkt eerst in de
koppelingenlijst en koppelt anders via Zapier, nooit met zelfgebouwde code
tegen een kale API. Zodra de koppeling er is, doet de tool mee als elke andere
optionele koppeling, achter dezelfde goedkeuringsmomenten.
