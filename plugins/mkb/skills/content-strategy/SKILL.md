---
name: content-strategy
description: >
  Analyseert verkoopgegevens uit het boekhoudpakket (Digibloq, Moneybird, Xero,
  Zoho Books; Exact Online via build-connector, e-Boekhouden via CSV), PayPal,
  Shopify of Stripe om de bestsellers en de blijvers te vinden, legt het seizoen
  eroverheen en maakt een geprioriteerde contentbriefing voor 30 dagen: wat je
  pusht, welke aanbiedingen je doet, wat je laat rusten. Alleen strategie, geen
  planning en geen beeld. Gebruik dit als de gebruiker vraagt "wat moet ik
  posten", "maak een contentplan", "wat verkoopt er goed", "wat moet ik deze
  maand promoten" of "waar moet ik het deze maand over hebben".
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Contentstrategie

## Snel aan de slag

Vraagt een mkb-ondernemer "wat moet ik deze maand posten?" of "wat is mijn contentplan?", dan doet deze skill het volgende:

1. **Haalt verkoopgegevens op** uit het boekhoudpakket, PayPal, Shopify of Stripe (transacties, omzet per product of dienst per datum)
2. **Zoekt patronen**: bestverkopende producten, blijvers, seizoenslijnen
3. **Legt context erover**: seizoen (opgegeven door de ondernemer of algemene seizoenspatronen van de branche), eerdere resultaten
4. **Maakt een briefing voor 30 dagen**: gerangschikte adviezen over wat je pusht, wat je laat rusten en welke aanbiedingen het overwegen waard zijn
5. **Vraagt goedkeuring van de ondernemer** voordat de briefing naar `social-content-engine` gaat om beeld te maken

De uitvoer is alleen strategie: geen planning, geen creatief materiaal.

---

## Werkwijze

### Stap 1: voorbereiding (branche bekend?)

Controleer of de branche van het bedrijf bekend is:

1. Kijk in het blok `## Business context` of in het bedrijfsprofiel van het gekoppelde boekhoudpakket of de branche is ingevuld
2. Ontbreekt die of staat er "onbekend":
   - Vraag: "Ik heb je branche nodig om de juiste seizoenspatronen te gebruiken. In welke branche zit je?" (bijvoorbeeld detailhandel, dienstverlening, SaaS)
   - Wijzig het profiel in het boekhoudpakket niet zelf; gebruik het antwoord alleen voor deze briefing, of laat de ondernemer het zelf in zijn profiel zetten
3. Is de branche bekend, ga dan door naar stap 2

### Stap 2: prioriteiten en maatstaven helder krijgen

Vraag bij de start:

- **"Hoe wil je dat ik 'bestsellers' meet?"**
  - Op totale omzet?
  - Op brutomarge?
  - Op verkoopsnelheid (hoe snel het verkoopt)?
  - Een combinatie?

- **"Heb je seizoenspatronen in je hoofd?"**
  - Zo ja: "Vertel erover" (leg de bekende seizoenen van de ondernemer vast)
  - Zo nee: "Dan gebruik ik algemene seizoenspatronen voor je branche, en ik zeg erbij dat het een aanname is"

### Stap 3: verkoopgegevens ophalen en analyseren

Haal gegevens op uit de gekoppelde bron (keuze van de ondernemer):

- **Periode:** de laatste 90 dagen (of de hele historie als er minder dan 90 dagen is)
- **Ophalen:** naam product of dienst, verkoopdatum, omzet (in euro, exclusief btw waar dat te onderscheiden is), aantal

**Aandachtspunten per koppeling:**

- **Boekhoudpakket** (Digibloq, Moneybird, Xero, Zoho Books; Exact Online via `build-connector`): haal factuurregels of omzet per product of dienst op. Tel de regels zelf op en vertrouw geen samenvattingsvelden; zie [`../../shared/boekhoudpakket-valkuilen.md`](../../shared/boekhoudpakket-valkuilen.md), en [`../../shared/connector-call-shapes.md`](../../shared/connector-call-shapes.md) voor de aanroepvorm per koppeling
- **PayPal:** haal transacties van de verkoper op via `list_transactions`. *Limieten:* loop je tegen een limiet aan, wacht dan 30 seconden en probeer het één keer opnieuw. Blijft het geblokkeerd, bied dan rustig aan: "PayPal remt af. Wil je overstappen op je boekhoudpakket of Shopify, of zal ik doorgaan met de gegevens die ik al heb opgehaald?"
- **Shopify of Stripe:** zie `reference/v2_sources.md`

**Helemaal geen koppeling?** Dan werkt het nog steeds, en dat is een volwaardige route, geen noodoplossing. Vraag de ondernemer zijn verkoophistorie te exporteren en te uploaden. Noem de export bij de naam die hij in zijn programma ziet, en zeg erbij dat menunamen kunnen verschillen:

- **Boekhoudpakket** (Digibloq, e-Boekhouden, Exact Online, Moneybird en andere): een omzetrapport per product, artikel of omzetcategorie over de laatste 90 dagen, of een export van de verkoopfacturen met factuurregels, als Excel of CSV
- **PayPal:** Activiteit, dan Downloaden, laatste 90 dagen, "Voltooide transacties" als CSV
- **Webwinkel** (Shopify, Wix of een andere): een export van bestellingen of verkopen per product over de laatste 90 dagen, als CSV

Elk daarvan bevat productnaam, datum, omzet en meestal aantal, en dat is alles wat stap 3 nodig heeft. Een geplakte lijst van wat er ongeveer wanneer verkocht is, werkt ook: zeg eerlijk dat de lezing grover is, en voer hem uit.

**Uitweg:** is er minder dan 3 maanden aan gegevens, gebruik dan algemene seizoenspatronen voor de branche van het bedrijf (bijvoorbeeld detailhandel, dienstverlening, webwinkel) en zeg dat het een aanname is, geen meting.

Bepaal:
- **Top 3 tot 5 bestsellers** (volgens de maatstaf van de ondernemer)
- **Onderste 3 tot 5 blijvers** (overweeg laten rusten of anders positioneren)
- **In opkomst** (wint terrein in de laatste 30 dagen)
- **In verval** (verliest terrein)

Een product dat niet in de gegevens voorkomt, heeft geen verkoop "nul" gehad: misschien ontbreekt het in de export. Zie [`../../shared/absent-is-not-zero.md`](../../shared/absent-is-not-zero.md).

### Stap 4: het seizoen erover leggen

- **Opgegeven door de ondernemer:** heeft hij seizoenspatronen gedeeld, weeg de adviezen daartegen
- **Algemene branchepatronen:** voor branches zonder sterke eigen gegevens (bijvoorbeeld "rond de aangiftetermijn voor de inkomstenbelasting hebben administratiekantoren het druk")
- **Timing:** markeer producten die op basis van het seizoen in de komende 30 dagen op- of afgeschaald moeten worden; denk ook aan Nederlandse momenten als Koningsdag, de zomervakantie per regio, Sinterklaas, Black Friday en de feestdagen

### Stap 5: de briefing voor 30 dagen bouwen

Opbouw:
- **Samenvatting** (1 à 2 zinnen: "Je bestsellers zijn X en Y. De verschuiving naar Z begint.")
- **Volop inzetten** (top 2 à 3 producten + aanbevolen invalshoek, bijvoorbeeld "klantverhaal over wat het oplevert", "uitlegvideo")
- **Gelijk houden** (middenmoters; zichtbaar houden, geen grote inspanning)
- **Anders positioneren of pauzeren** (blijvers; overweeg korting, bundelen of pauzeren)
- **Seizoenskansen** (wat er volgende maand aankomt waar je nu al op moet voorsorteren)
- **Aanbevolen aanbiedingen** (bundel, korting of proefperiode, op basis van de gegevens)

Richtlengte: **200 tot 400 woorden** (kort en bruikbaar, geen opstel).

Noem in de briefing alleen prijzen, kortingen en voorwaarden die de ondernemer zelf hanteert of die uit de gegevens komen. Een voorgestelde aanbieding is een voorstel, geen vaststaand aanbod.

### Stap 6: goedkeuring van de ondernemer en bijstellen

Leg de briefing aan de ondernemer voor. Vraag:
- "Klopt dit met je gevoel?"
- "Iets aanpassen?"
- "Zal ik dit doorgeven aan social-content-engine om de content te maken?"

Stel bij als dat nodig is; is hij goedgekeurd, geef de definitieve briefing dan terug als gestructureerde JSON (klaar voor de volgende tools).

---

## Meer bronnen, en direct aanroepen

Lees `reference/v2_sources.md` voor de indeling:

- **Shopify:** verkoopsnelheid per SKU, resultaten per variant en productfoto's die direct doorstromen naar het maken van beeld
- **Stripe:** abonnementen en terugkerende omzet, waar dat van toepassing is

### Direct aanroepen

Vraagt de ondernemer om een verkoopbriefing, voer dit dan uit en geef de briefing terug. Stuur hem nergens anders heen.

## Valkuilen en randgevallen

Zie [`reference/gotchas.md`](reference/gotchas.md) voor veelvoorkomende valkuilen.

---

## Voorbeelden

Zie [`reference/examples/`](reference/examples/) voor uitgewerkte voorbeelden.

---

## Uitvoer

**Lever de briefing voor 30 dagen in de vorm die de ondernemer heeft vastgelegd, nooit standaard als markdownbestand.** Kijk naar `Output preference` in het blok `## Business context` (regel uit de gedeelde stijlgids, `../../shared/artifact-style.md`):

- **Visueel artifact (de standaard):** toon de briefing als HTML-pagina in de huisstijl: wat je vooraan promoot, het waarom achter elke keuze met de getallen in tabular-nums, en het kanaaladvies per push. De gestructureerde JSON voor de volgende tools gaat ongewijzigd mee; die is invoer voor andere skills, geen tweede product.
- **Voorkeur docx / md / notion / canva:** lever dezelfde inhoud in die vorm: een DOCX- of markdownbestand, een Notion-pagina via de koppeling (benoemde bestemming, nooit iets overschrijven), of een Canva Doc via de Canva-koppeling (elke keer een nieuw ontwerp, met de datum in de naam; tabellen worden lijsten). Is Notion of Canva niet gekoppeld, val dan terug op het visuele artifact en zeg dat dat de reden is.
- **Beste voor de skill:** gebruik het visuele artifact; deze uitvoer is een beslispagina, geen lopende tekst.

## Na de briefing

De briefing voor 30 dagen is goedgekeurd en klaar om mee aan de slag te gaan. De logische volgende stap is "maak de content": `social-content-engine` maakt van de briefing de vaste planning en de berichten. Ook dichtbij: "voer deze briefing uit" (`canva-creator`) voor een campagne in één keer vanuit precies deze briefing, en "werkt mijn marketing" (`growth-pulse`) om te zien of de push van vorige maand iets opleverde. Bied er hooguit drie aan, en sla alles over wat de ondernemer in deze sessie al heeft afgeslagen.

## Een tool gebruiken die hier niet staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de ondernemer dat deze werkwijze een tool gebruikt die niet gekoppeld of genoemd is, bied dan `build-connector` aan: dat kijkt eerst in de koppelingenlijst en koppelt anders via Zapier, nooit met zelfgebouwde code tegen een kale API. Bestaat de koppeling eenmaal, dan doet de tool mee zoals elke andere optionele koppeling, onder dezelfde goedkeuringsmomenten.
