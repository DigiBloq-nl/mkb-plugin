> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen

## Valkuil: de stap die de waarde laat zien overslaan als koppelen lang duurt

**Waarom het ertoe doet:** koppelt de ondernemer een tool en gaat Claude direct door naar de vragen, dan valt het kwartje nooit. De stap die de waarde laat zien, zorgt dat de ondernemer erop vertrouwt dat de inrichting de moeite waard is, en maakt het verschil tussen deze skill en een formulier invullen.

### ✗ Fout

> "Mooi, Moneybird is gekoppeld! Dan stel ik je nu een paar vragen over je bedrijf."

Slaat het recept helemaal over. De ondernemer weet niet wat hij net heeft aangezet.

### ✓ Goed

> "Moneybird is gekoppeld. Ik haal je kasstroom van de afgelopen 30 dagen op; dat duurt ongeveer 10 seconden."
> *[draait cash-flow-snapshot, toont de uitkomst]*
> "Dat kan ik altijd voor je doen als je de cijfers wilt zien. Dan nu een paar vragen over je bedrijf..."

De demonstratie komt voor het gesprek, elke keer, zonder uitzondering.

---

## Valkuil: alle vragen tegelijk stellen

**Waarom het ertoe doet:** vijf vragen in één keer voelen als een formulier, niet als een gesprek. Ondernemers antwoorden dan vluchtig of haken af. Een gesprekstempo geeft betere antwoorden en meer mensen maken het af.

### ✗ Fout

> "Om je op weg te helpen wil ik weten: (1) Wat voor bedrijf heb je? (2) Hoeveel medewerkers? (3) Wat zijn je grootste ergernissen? (4) Welke tools gebruik je? (5) Hoe vaak wil je dat ik me meld?"

### ✓ Goed

Stel elke vraag, wacht het volledige antwoord af, stel dan de volgende. Beperk het tot drie (branche, ergernissen, tools) als de ondernemer laat merken dat hij haast heeft; sla die drie nooit over.

---

## Valkuil: context bewaren zonder eerst het profiel te laten zien

**Waarom het ertoe doet:** stil bewaren voelt opdringerig en neemt de ondernemer de kans om verkeerd begrepen antwoorden te verbeteren. Het conceptprofiel laten zien is ook een natuurlijke bevestiging dat Claude het goed heeft begrepen; vaak komt er zo een correctie boven die de ondernemer anders niet had genoemd.

### ✗ Fout

> "Duidelijk, ik heb je bedrijfsprofiel bewaard!"

Geen voorbeeld, geen goedkeuring: de ondernemer weet niet wat er is opgeslagen.

### ✓ Goed

> "Dit ga ik bewaren als je bedrijfsprofiel. Zeg het als er iets moet worden aangepast:"
>
> ```
> Business: IJzerwarenhandel De Linde, winkel in gereedschap en ijzerwaren
> Size: 4 mensen (de ondernemer meegerekend)
> Top headaches: gaten in de kas · aannemers die traag betalen · roosters voor parttimers
> Connected tools: Moneybird, Gmail
> Country: NL
> Currency: EUR
> Financial year end: 31 december
> Weekly cadence: weekcheck elke maandag
> Onboarded: 2026-04-23
> ```
>
> "Klopt dit? Ik bewaar het zodra je bevestigt."

Laat het blok zien, wacht op goedkeuring, schrijf dan.

---

## Valkuil: het platform aanprijzen in plaats van wat het doet

**Waarom het ertoe doet:** ondernemers weten al wat HubSpot, Moneybird, Gmail en een agenda doen. Leest het advies als een productpagina ("HubSpot: één plek voor elke lead, klant, deal en elk gesprek..."), dan komt het over als reclame, niet als advies. De ondernemer haakt af precies wanneer je zijn aandacht nodig hebt.

### ✗ Fout

> "1. HubSpot (CRM): één plek voor elke lead, klant, deal en elk gesprek. Als het erin zit, kan ik bepalen wie je vandaag belt, opvolgmails opstellen, notities uit je inbox vastleggen en deals zien die stilvallen.
>
> 2. Gmail: in je mail zit de meeste chaos: toezeggingen die in draadjes verdwijnen, klantvragen die op een antwoord wachten, dingen die erdoorheen glippen. Als je je inbox koppelt, kan ik laten zien wat echt een antwoord nodig heeft..."

Leest als reclame voor HubSpot en Gmail. Er wordt iets aan de ondernemer verkocht.

### ✓ Goed

> "Voor het opvolgen van klanten wil ik twee dingen: een CRM en je inbox.
>
> Welk CRM gebruik je nu?"
>
> *(Ondernemer: "Pipedrive.")*
>
> "Duidelijk. Voor Pipedrive is er nog geen koppeling in deze plugin. Twee mogelijkheden: ik kan Pipedrive via Zapier koppelen; dat kost ongeveer tien minuten inrichten en daarna werken het rangschikken van leads en opgestelde opvolgmails vanuit Pipedrive. Of je exporteert je leads als CSV wanneer je een bellijst wilt, en dan werk ik daarmee. Wat heeft je voorkeur?"

Noemt de functie, vraagt wat de ondernemer gebruikt zonder een pakket te noemen, biedt de Zapier-koppeling en de terugvalroute aan met de afweging in één regel per optie, en laat de keuze bij de ondernemer. Stelt nooit voor over te stappen op een CRM dat de plugin toevallig ondersteunt. Vraagt de ondernemer "welk CRM moet ik nemen?", dan is dat een uitdrukkelijke uitnodiging: beschrijf wat elke koppeling in de categorie oplevert, alfabetisch en in evenveel woorden, en laat hem kiezen.

---

## Valkuil: een pakket aanraden omdat de plugin het heeft

**Waarom het ertoe doet:** de plugin is neutraal. Een ondernemer met e-Boekhouden die hoort "koppel eerst Moneybird", hoort dat zijn pakket tweederangs is, en een ondernemer zonder boekhoudpakket die een bepaald pakket aangeraden krijgt, hoort reclame. Allebei fout. Dat geldt ook voor Digibloq, het pakket van de makers van deze versie. De regel staat in `../../../shared/connector-neutrality.md`.

### ✗ Fout

> "Laten we eerst Digibloq koppelen; dan kan ik altijd je banksaldo ophalen."

### ✓ Goed

> "Laten we met je boekhouding beginnen. Welk pakket gebruik je?"
>
> *(Ondernemer: "e-Boekhouden.")*
>
> "Dan e-Boekhouden. Daar heeft deze plugin geen eigen koppeling voor. Ik kan hem via `build-connector` koppelen (via Zapier, als e-Boekhouden daar beschikbaar is), of je exporteert je openstaande posten als CSV en ik werk daarmee. Wat wil je?"

Vraag naar de categorie, koppel wat de ondernemer noemt. Heeft hij niets in de categorie, zeg dan wat de route zonder koppeling hem oplevert en noem de categorie ("als er een boekhoudpakket gekoppeld is, wordt dit vollediger"), geen product.
