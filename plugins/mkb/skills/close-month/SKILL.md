---
name: close-month
description: Sluit de boeken af en maakt er een beslissing van, als keten van drie schakels. month-end-prep sluit de administratie aan met elke gekoppelde betaalprovider en schrijft de toelichting bij de winst-en-verliesrekening, cash-flow-snapshot ververst daarna de prognose voor 30, 60 en 90 dagen op basis van de net afgesloten cijfers in plaats van de ruwe, en report-builder maakt het afsluitpakket en verspreidt het. Vereist een boekhoudpakket (Digibloq, Moneybird, Xero of Zoho Books; e-Boekhouden en Exact Online via een export of build-connector) en gebruikt PayPal, Shopify en Stripe als die gekoppeld zijn, met als terugval rekeningafschriften of CSV-uploads. Gebruik dit bij "sluit de maand af", "maandafsluiting", "doe de maandafsluiting", "sluit de boeken", "sluit de bank aan", "stuur het maandpakket naar mijn boekhouder", of als de ondernemer vraagt waarom omzet of marge vorige maand veranderde. Wil de ondernemer alleen de aansluiting en de meldingen, zonder nieuwe prognose en zonder pakket te verspreiden, gebruik dan meteen month-end-prep.
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

Draai de keten voor de maandafsluiting. Eerst afsluiten, dan een prognose op
de afgesloten boeken, dan publiceren. De volgorde is het product.

Lees de argumenten:
- `--month` (standaard: de vorige kalendermaand): `JJJJ-MM`
- `--save-to` (standaard `files`): `files` (Drive of OneDrive), `desktop`, of
  `both`

**Een boekhoudpakket is vereist**: Digibloq, Moneybird, Xero of Zoho Books,
wat er gekoppeld is; ze zijn gelijkwaardig
(`../../shared/connector-neutrality.md`). e-Boekhouden en Exact Online hebben
geen koppeling in deze plugin; daarvoor geldt de exportroute van
`month-end-prep` of een koppeling via `build-connector`. Is er geen pakket
bereikbaar, stop dan en zeg dat. Aansluiten zonder boekhoudpakket is geen
maandafsluiting. Bied de CSV-route van `month-end-prep` aan in plaats van een
half pakket te maken. Zijn er twee pakketten gekoppeld, vraag dan in welk
pakket de boeken staan die worden afgesloten, en noem het in het pakket.

## Stap 1: afsluiten en aansluiten (month-end-prep)

Draai `month-end-prep` voor de gekozen maand, van begin tot eind.

- **In:** de gekozen maand.
- **Uit:** de aansluittabel, de gemelde posten (niet gecategoriseerd,
  vermoedelijk dubbel, ontbrekende bonnen), de toelichting bij de
  winst-en-verliesrekening, en het afsluitpakket als XLSX plus een pdf van
  één pagina.
- **Goedkeuring:** het eigen akkoord van `month-end-prep` in stap 6 blijft
  gelden. De ondernemer handelt elke gemelde post af, of slaat hem
  uitdrukkelijk over, voordat er verderop iets draait.

**Deze stap is eigenaar van de cijfers.** Niets verderop in de keten
hercategoriseert een transactie of stelt de omzet bij.

### Het harde goedkeuringsmoment vóór stap 2

Begin niet aan de prognose voordat de ondernemer de afsluiting heeft
goedgekeurd. Zeg duidelijk wat er wacht:

> "De boeken van april zijn afgesloten: € 3.200 aan verschillen opgelost,
> twee bonnen ontbreken nog. Zal ik je kasprognose verversen op basis van deze
> afgesloten cijfers?"

Staan er nog gemelde posten open, noem ze dan en vraag of de prognose toch
moet worden gemaakt. Een prognose op elf niet gecategoriseerde transacties is
een prognose op een gok, en de ondernemer moet weten welke van de twee hij
krijgt.

## Stap 2: prognose op de afgesloten boeken (cash-flow-snapshot)

Draai `cash-flow-snapshot` met de aangesloten maand als historische basis.

- **In:** de cijfers van de afgesloten maand uit stap 1: hoe snel debiteuren
  echt betaalden, de vaste lasten zoals ze zijn geboekt, de echte
  uitbetalingsvertraging.
- **Uit:** de prognose voor 30, 60 en 90 dagen met bandbreedtes en risico's
  bij naam.
- **Goedkeuring:** geen. De prognose leest alleen.

**Zeg in de uitvoer waarom deze volgorde ertoe doet.** Een prognose op ruwe
boeken neemt elke verkeerd geboekte uitgave en elke niet gekoppelde
uitbetaling over. Draai je hem na de afsluiting, dan is het betaalgedrag echt
en klopt de ondergrens van de vaste lasten. Eén regel is genoeg:

> "Deze prognose is gebouwd op de afgesloten boeken van april, dus het
> betaalgedrag en de vaste lasten zijn aangesloten cijfers, niet de ruwe
> mutaties."

Bracht de afsluiting iets aan het licht dat de prognose verandert (een dubbele
leveranciersfactuur verwijderd, een uitbetaling eindelijk gekoppeld), noem dan
het verschil met de prognose van vorige maand.

## Stap 3: publiceren en verspreiden (report-builder)

Draai `report-builder` om de afsluiting te bundelen en te leveren.

- **In:** de toelichting en het pakket uit stap 1, de prognose uit stap 2.
- **Uit:** het samengevoegde afsluitpakket: eerst de samenvatting in de chat,
  dan de werkmap. Sla de definitie op, zodat de afsluiting van volgende maand
  hetzelfde pakket maakt zonder dat het opnieuw beschreven hoeft te worden.
- **Goedkeuring:** opslaan op de eigen schijf van de ondernemer gaat
  automatisch. **Versturen naar een boekhouder, accountant of iemand anders
  niet**: stel het bericht op, laat het zien en wacht.

Voeg samen, niet aan elkaar nieten. Het pakket vertelt: hoe de maand was, wat
de boeken zeggen, hoe de komende 90 dagen er op basis van die boeken uitzien,
en wat er nog openstaat.

Voorbeeld (fictief), Installatiebedrijf De Wit: "April is afgesloten op een
omzet van € 84.200, 6% hoger dan maart. De marge bleef op 38%. Twee bonnen
ontbreken nog. De prognose voor 30 dagen is netto € 11.400 in het midden; de
€ 12.400 van Hoveniersbedrijf Kreek is de onzekere factor."

## Wat je niet doet

- **Maak geen prognose voordat de afsluiting is goedgekeurd.** De volgorde is
  de hele reden dat dit een keten is.
- **Herstel een gemelde post niet automatisch.** Laat het gat zien, adviseer
  de actie, wacht.
- **Verwijder een vermoedelijke dubbele boeking niet zonder uitdrukkelijke
  bevestiging.** Laat beide records naast elkaar zien.
- **Stel verderop geen getal opnieuw vast.** Stap 1 is eigenaar van de boeken;
  latere stappen nemen ze over.
- **Verstuur het pakket niet naar een boekhouder of accountant zonder
  goedkeuring.**
- **Ga niet door zonder boekhoudpakket.** Zeg per soort wat er ontbreekt, en
  bied de CSV-route aan.
- **Doe geen btw-aangifte.** Ligt het einde van een btw-tijdvak in deze maand,
  noem dat dan en verwijs naar de btw-voorbereiding; de aangifte zelf doet de
  ondernemer of de accountant (`../../shared/nl-fiscaal-kader.md`).

## Uitvoer

Sluit af met een samenvatting van één alinea: omzet en marge, gaten die nog
openstaan, het midden van de prognose voor 30 dagen en het grootste risico,
en de bestandspaden. Is iets overgeslagen in plaats van opgelost, zet het dan
in een lijst, zodat de ondernemer erop terug kan komen.

Toon de samengevoegde afsluiting ook als één HTML-pagina in de huisstijl
(`../../shared/artifact-style.md`), als aanvulling op de samenvatting in de
chat en de pakketbestanden, nooit in plaats daarvan. Omzet, marge in procenten
en het midden van de prognose voor 30 dagen zijn kerncijfers met hun
vergelijking als toelichting; de aansluiting en de gemelde posten staan in een
tabel met tabelcijfers en een statuslabel per regel (goed: aangesloten,
waarschuwing: overgeslagen, kritiek: niet opgelost); de prognose voor 30, 60
en 90 dagen krijgt een eigen blok; de afvinklijst met open punten sluit de
pagina af.

## Na de run

Eén regel: de maand is afgesloten, de prognose ververst, het pakket gemaakt.
Daarna de meest relevante volgende stap, met hooguit twee andere in de buurt:

- Als de prognose een risico bij de lonen meldde: "kan ik de lonen betalen"
  draait `/plan-payroll`.
- "Wie moet mij nog betalen?" draait `invoice-chase` op de debiteuren die de
  afsluiting net heeft bevestigd.
- "Het weekpakket, op vaste tijd" draait `/report-pack`, zodat deze cijfers
  terugkomen.

Hooguit drie aanbiedingen. Herhaal nooit een aanbod dat de ondernemer deze
sessie al heeft afgeslagen.

## Een tool gebruiken die hier niet staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de
ondernemer deze stroom laten lopen via een tool die niet gekoppeld is of hier
niet staat (bijvoorbeeld e-Boekhouden, Exact Online, Mollie of de eigen bank),
bied dan `build-connector` aan. Die kijkt eerst in de koppelingenlijst en
koppelt anders via Zapier, nooit met zelfgebouwde code tegen een kale API.
Zodra de koppeling er is, doet de tool mee als elke andere optionele
koppeling, achter dezelfde goedkeuringsmomenten.
