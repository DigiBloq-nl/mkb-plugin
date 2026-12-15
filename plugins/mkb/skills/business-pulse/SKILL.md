---
name: business-pulse
description: >
  Maakt voor de mkb-ondernemer een overzicht van één pagina over het hele
  bedrijf: geld op de bank en openstaande posten (het boekhoudpakket:
  Digibloq, Moneybird, Xero of Zoho Books), de verkoop (PayPal, Shopify,
  Stripe), beweging in de pijplijn (HubSpot), afspraken van deze week
  (agenda), dringende punten (Gmail, Slack) en het ene ding dat vandaag
  aandacht nodig heeft. Probeert uit zichzelf elke beschikbare koppeling en
  werkt met wat er gekoppeld is: één koppeling geeft een gedeeltelijk beeld,
  alles gekoppeld geeft het volledige beeld. Gebruik deze skill als de
  ondernemer vraagt hoe het met het bedrijf gaat, een momentopname wil, een
  dagoverzicht of een vrijdagterugblik, of iets zegt als "hoe staan we
  ervoor", "wat mis ik", "praat me even bij over de zaak" of "geef me een
  stand van zaken". Een overzicht voor het begin van de week gaat naar
  /monday-brief, dat deze skill als eerste stap draait.
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Bedrijfspols

Eén vraag, één pagina. Haal actuele gegevens uit elke gekoppelde tool, vat ze samen in één overzicht dat je in een oogopslag leest, en laat het ene ding zien waar de ondernemer vandaag mee aan de slag moet. Doe het werk zelf; vraag de ondernemer niet om de gegevens te helpen zoeken.

## Stap 1: haal de gegevens tegelijk op

**Doe alle aanroepen naar koppelingen in één parallelle ronde.** Zie `reference/data_sources.md` voor welke tool welk getal levert. Haal niet een voor een op; dan wordt een skill van 30 seconden een pijnlijke wachttijd.

Koppelingen die je tegelijk probeert:

- **Boekhoudpakket** (Digibloq, Moneybird, Xero of Zoho Books, gelijkwaardig): banksaldo, omzet deze maand tot nu toe, openstaande debiteuren, facturen over de vervaldatum. Zoho Books heeft geen winst-en-verliesrapport in de koppeling, dus daar is de omzetregel gefactureerde omzet, en dat staat er dan ook bij.
- **PayPal**: ontvangsten van de afgelopen 7 dagen, verkooptrend, mislukte of nog lopende betalingen (als gekoppeld).
- **Stripe**: uitbetalingen en verkooptrend, mislukte betalingen en nieuwe geschillen (disputes). Een vers geschil gaat direct naar de aandachtslijst (als gekoppeld).
- **HubSpot**: pijplijn per fase, verschoven en gewonnen deals, deals die stil zijn gevallen, nieuwe leads.
- **Google Calendar**: belangrijke afspraken, deadlines en gebeurtenissen deze week en de komende 7 dagen.
- **Gmail**: draadjes die als dringend zijn gemarkeerd, klachten van klanten, verzoeken met een deadline.
- **Slack**: dringende interne signalen, draadjes waar de ondernemer naar moet kijken.
- **DocuSign**: documenten die al een paar dagen op een handtekening wachten, met naam. Dat is geld dat op een handtekening wacht (als gekoppeld).
- **Zoho Desk**: open tickets en escalaties (als gekoppeld).
- **Shopify**: bestellingen, omzet, verkooptrend en problemen met verzenden, zodat een webwinkel zijn echte dag ziet (als gekoppeld).

Salarisadministratie (Loket, Nmbrs), Mollie, Microsoft 365 en e-Boekhouden of Exact Online hebben in deze plugin geen eigen koppeling. Zijn ze via `build-connector` gekoppeld, dan doen ze mee zoals elke andere optionele koppeling; anders laat je ze weg zonder erover te beginnen.

Geeft een koppeling een fout of geen gegevens, noteer dat voor jezelf en ga door. Laat de pols nooit vastlopen op één slechte koppeling.

**Terugval boekhoudpakket**: geeft het pakket een onverwachte toestand (niet gekoppeld, synchronisatie bezig, leeg antwoord), zet dan in het onderdeel Geld "n.v.t.: boekhoudpakket niet beschikbaar" (met de naam van het pakket) en ga door. Probeer het niet opnieuw en vraag de ondernemer niet om opnieuw te koppelen.

**Terugval Gmail**: de aanmelding bij Gmail hapert af en toe. Geeft de aanroep een fout, sla dan het onderdeel Aandachtslijst stil over en zet "Gmail niet beschikbaar" in de bijlage. Laat geen foutmelding midden in de pols zien.

**Helemaal niets gekoppeld is een gewone route, geen mislukking.** Zijn alle koppelingen onbeschikbaar, stop dan niet en stuur de ondernemer niet weg om eerst dingen te koppelen. Vraag één keer, in één kort bericht, naar de paar getallen die de pols dragen:

- Hoeveel geld staat er nu op de bank, en ongeveer hoeveel was dat een week geleden
- Wat staat er open: facturen die klanten nog moeten betalen, rekeningen die jij nog moet betalen
- De verkoop deze week tegenover een normale week, ook als het een schatting is
- Waar je je deze week al zorgen over maakt

Bouw uit die antwoorden dezelfde pols van één pagina, zet bij de bron "opgegeven door de ondernemer, niet opgehaald" en laat elk onderdeel weg waar geen getal voor is. Typt de ondernemer liever geen getallen, wijs dan op de skills die met een export werken: `cash-flow-snapshot` en `report-builder` nemen allebei een CSV-bestand. Zeg er eerlijk bij dat dat een gedeeltelijk beeld geeft, niet het hele.

## Stap 2: bereken de kerncijfers

Lees `reference/thresholds.md` voor de grenzen van groen, geel en rood. Bereken:

- **Ouderdomsanalyse debiteuren**: openstaande facturen uit het boekhoudpakket gegroepeerd naar dagen na de vervaldatum (0-30, 31-60, 61 en meer)
- **Dekking van de pijplijn**: gewogen pijplijn in HubSpot gedeeld door het omzetdoel per maand
- **Omzettrend**: omzet deze maand uit het boekhoudpakket tegenover vorige maand (of de afgelopen 7 dagen uit PayPal, Shopify of Stripe tegenover de 7 dagen daarvoor)

Geef elk onderdeel een status 🟢/🟡/🔴. Leverde een bron niets op, zet het kerncijfer dan op "n.v.t." en noem het in de bijlage.

## Stap 3: wijs risico's uit jezelf aan

Zoek naar punten waar iets mee moet. Elk risico noemt een concreet record en een volgende stap. "Een paar facturen te laat" heeft niemand iets aan; "€ 3.400 van Bakkerij De Linde, 47 dagen over de vervaldatum, geen reactie sinds 12 maart" wel.

- Facturen in het boekhoudpakket die meer dan 30 dagen over de vervaldatum zijn: noem klant, bedrag en aantal dagen
- Deals in HubSpot zonder activiteit in 7 dagen of langer, of met een sluitdatum in het verleden die nog openstaan
- Maildraadjes die als dringend zijn gemarkeerd of woorden bevatten als "escalatie", "klacht", "opzeggen", "terugbetaling" (en hun Engelse tegenhangers als klanten in het Engels mailen)
- Mislukte of nog lopende betalingen in PayPal of Stripe boven de grens in `reference/thresholds.md` (200 in de valuta van het bedrijf)

## Stap 4: stel de uitvoer samen

Gebruik precies de opzet uit `reference/output_template.md`. Neem alleen onderdelen op waar echte gegevens voor zijn; laat de kop weg van koppelingen die niet beschikbaar waren. Pas de diepgang aan de vraag aan: een losse "hoe gaat het" krijgt een uitgebreider overzicht, "even snel een stand van zaken voor een gesprek" een strakker.

Het verband leggen tussen koppelingen is waar deze skill zijn waarde haalt. Hangt een Slack-bericht samen met een vastgelopen deal in HubSpot, laat dat verband dan zien bij Prioriteit 1. Juist die samenhang maakt de pols nuttiger dan elke tool apart openen.

Schrijfregels:
- Eerst het getal, dan de woorden. Schrijf nooit "de omzet is gezond", maar "€ 43k deze maand, ▲ 8% ten opzichte van vorige maand" en laat het oordeel aan de ondernemer.
- Elk getal krijgt waar mogelijk het verschil met de vorige periode. Ook een stand (het banksaldo) krijgt het verschil met vorige week.
- Namen en bedragen, geen bijvoeglijke naamwoorden. "€ 4.200 van Installatiebedrijf Van Dam, 23 dagen te laat" zegt meer dan "enkele zorgelijke debiteuren".
- Geen opvulling. Is er in een onderdeel niets te melden, schrijf dan "Geen wezenlijke veranderingen" en ga verder.

## Stap 5: lever de polspagina op

Naast de pols in de chat, nooit in plaats daarvan, lever je de volledige pols
op volgens de opgeslagen voorkeur van de ondernemer, nooit standaard als
markdown-bestand. Kijk in het blok `## Business context` naar `Output
preference` (gedeelde stijlregel, `../../shared/artifact-style.md`):

- **Visuele pagina (de standaard):** maak van de pols een HTML-pagina in de
  huisstijl. Banksaldo, omzet deze maand en gewogen pijplijn worden
  cijfertegels met het verschil als regel eronder; de 🟢/🟡/🔴 van elk
  onderdeel wordt een statuslabel (goed, let op, kritiek); de risico's op de
  aandachtslijst staan in een tabel met bedragkolommen in tabelcijfers
  (tabular-nums); Prioriteit 1 krijgt een eigen paneel bovenaan; niet
  beschikbare koppelingen staan in één rustige regel in de bijlage.
- **Voorkeur docx, md, notion of canva:** lever dezelfde inhoud in die vorm:
  een DOCX- of markdown-bestand, een Notion-pagina via de koppeling (met
  opgegeven bestemming, nooit iets overschrijven) of een Canva-document via de
  Canva-koppeling (elke run een nieuw ontwerp met de datum in de naam; tabellen
  worden lijsten). Is Notion of Canva niet gekoppeld, val dan terug op de
  visuele pagina en zeg dat dat de reden is.
- **Beste vorm per skill:** gebruik de visuele pagina. Een pols lees je even
  door, die berg je niet op.

## Stap 6: bewaren en delen (één keer)

Bied na de pols één keer aan:
- "Zal ik dit als bestand bewaren?" (gebruik de bestandskoppeling als die er is; dat betekent een kopie in hun drive, niet een tweede HTML-download naast de pagina)
- "Zal ik dit in je Slack zetten?" (alleen als Slack gekoppeld is en de ondernemer het bevestigt; schrijven in Slack vraagt altijd uitdrukkelijke toestemming)

Zegt de ondernemer ja, doe het dan. Zegt hij nee of reageert hij niet, ga dan verder en vraag het niet nog eens.

## Na de run

Sluit af met één regel over wat de pols heeft bekeken, dan de ene meest
logische volgende stap en hooguit twee andere die ervoor in de buurt liggen:

- Staat geld of debiteuren op rood: "wie moet mij nog betalen" start `invoice-chase`.
- Gaan de vragen vooral over groei: "werkt mijn marketing" start `growth-pulse`.
- Om dit vast te laten terugkomen: "maandagoverzicht" start elke week `/monday-brief`.

Hooguit drie aanbiedingen. Herhaal nooit een aanbod dat de ondernemer deze sessie al heeft afgeslagen.

## Smallere varianten

De ondernemer kan om een smallere snede vragen:

- **"Alleen geld" / "financiële check"**: alleen Geld en financiën plus risico's rond debiteuren
- **"Alleen de pijplijn" / "hoe staan de deals"**: alleen het onderdeel Pijplijn plus vastgelopen deals
- **"Aandachtslijst" / "is er iets dringends"**: alleen de Aandachtslijst plus alle risico's, geen kerncijfers
- **"Even snel voor een gesprek"**: alleen de Samenvatting en Prioriteit 1, geen volledige onderdelen

## Wat je niet doet

- **Vraag geen toestemming voordat je gegevens ophaalt.** Is de skill gestart, draai hem dan. "Zal ik in je boekhouding kijken?" maakt het hele nut ongedaan.
- **Verzin of schat geen getallen.** Leverde een bron niets op, schrijf dan uitdrukkelijk "n.v.t.". Vul een gat nooit met gissingen (`../../shared/absent-is-not-zero.md`).
- **Laat het verschil niet weg.** Een getal zonder vergelijking is een gemist inzicht. Is er geen vorige periode om mee te vergelijken, schrijf dan "(geen eerdere meting)" in plaats van het veld weg te laten.
- **Toon geen koppelingsfouten midden in de pols.** Zet ze in de bijlage. De pols begint met wat wel is opgeleverd.
- **Vertrouw geen samenvattend totaal uit een rapport van het boekhoudpakket.** Kosten, marge en de ouderdomsbakken van crediteuren komen uit de regels of uit de detailaanroep (`../../shared/boekhoudpakket-valkuilen.md`).

## Meer bronnen, en vaste momenten

Lees `reference/v2_sources.md` voor de koppeling:

- **Shopify**: bestellingen, omzet en verzendstatus, zodat een webwinkel zijn echte dag in de pols ziet
- **Elk boekhoudpakket**: Digibloq, Moneybird, Xero of Zoho Books voeden het onderdeel Geld en financiën; ze zijn gelijkwaardig (`../../shared/connector-neutrality.md`). Zijn er twee gekoppeld, dan wijst de ondernemer er een aan als leidende bron voor de totalen

De pols bouwt nog steeds op wat er gekoppeld is en wordt netjes kleiner als er minder is: één koppeling geeft een gedeeltelijke pols, alles gekoppeld het volledige beeld.

### Vaste momenten

Deze skill kan op een vast moment draaien, en dat moment bepaalt de vorm:

| Moment | Wanneer | Vorm |
|---|---|---|
| Maandag | Begin van de week | Volledige pols, vooruitkijkend. Wat komt eraan en wat vraagt aandacht |
| Vrijdag | Eind van de week | Terugblik. Wat bewoog, wat is binnen, wat schoof op |

Inplannen is een eigenschap van deze skill, geen reden voor een aparte opdracht.

Bied een vast ritme één keer aan, na een pols waar de ondernemer iets aan had. Vraag het niet twee keer.

## Referentiebestanden

- `reference/data_sources.md`: welke tool van welke koppeling welk kerncijfer levert, met terugvalroutes
- `reference/thresholds.md`: grenzen voor 🟢/🟡/🔴, per ondernemer aan te passen
- `reference/output_template.md`: de vaste markdown-opzet; wijk er niet van af
- `reference/gotchas.md`: bekende valkuilen (toestand van het boekhoudpakket, aanmelding Gmail, schrijven in Slack)

## Een tool gebruiken die er niet bij staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de ondernemer dat deze skill een tool gebruikt die niet gekoppeld is of hier niet staat (bijvoorbeeld e-Boekhouden, Exact Online of Mollie), bied dan `build-connector` aan. Die kijkt eerst in de lijst met officiële koppelingen en koppelt anders via Zapier, nooit met zelfgebouwde code tegen een kale API. Een export (CSV) kan ook. Bestaat de koppeling eenmaal, dan doet de tool in deze skill mee zoals elke andere optionele koppeling, met dezelfde goedkeuringsmomenten.
