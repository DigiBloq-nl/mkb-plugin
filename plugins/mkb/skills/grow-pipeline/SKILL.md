---
name: grow-pipeline
description: Vult de pijplijn van begin tot eind zonder dat de ondernemer erbij hoeft te blijven. Leest de markt en de concurrentie voor context, maakt een gerangschikte lijst van potentiële klanten met naam en bij elk een reden, schrijft persoonlijke berichten in de eigen stem van de ondernemer (binnen de AVG en de Telecommunicatiewet) en legt elk contactmoment vast in het CRM. Koppelt lead-finder, outreach-composer en crm-autopilot achter een marktverkenning op internet, met goedkeuring van de ondernemer bij elke overdracht. Gebruik dit zodra de ondernemer meer pijplijn wil in plaats van één los onderdeel, ook bij "ik heb meer leads nodig", "vul mijn pijplijn", "wie moet ik bellen en wat zeg ik", "zoek klanten zoals mijn beste en benader ze", "maak een lijst en schrijf de mails" of "het is stil in de verkoop, zorg dat er iets gebeurt". Gebruik het als de ondernemer in het algemeen nieuw werk wil, in plaats van om een lijst of één mail te vragen.
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

Voer de keten voor pijplijnopbouw uit: een marktverkenning op internet voor context, daarna `lead-finder` voor de lijst, `outreach-composer` voor de tekst en `crm-autopilot` voor het vastleggen. Elke skill houdt zijn eigen goedkeuringsmomenten, en deze opdracht versoepelt er geen enkele.

Koppelingen: Apollo (of Clay) plus HubSpot is de volledige route. Gmail voegt versturen toe (een andere mailbox via `build-connector`). Een videobelpakket zoals Zoom of Teams is in deze plugin niet gekoppeld; via `build-connector` kan het opgenomen kennismakings- en verkoopgesprekken toevoegen aan het vastleggen in stap 4, alleen lezen en alleen gesprekken die de ondernemer zelf organiseerde of bijwoonde. Zonder al die koppelingen gaat er onderzoek op internet plus een geüploade klanten-CSV in, komen er een gerangschikte lijst en klaargezette berichten uit die de ondernemer zelf verstuurt, en staat het logboek in een spreadsheet. Dat is een echte ronde.

## Stap 1: eerst de marktcontext (onderzoek op internet)

Doe deze stap hier zelf en beperk hem tot wat de doelgroepkeuze bepaalt, geen volledig weekoverzicht. Bekijk openbare bronnen over de concurrenten van de ondernemer en hun markt: websites en prijzen, advertenties en sociale media, vacatures en nieuws.

**In:** de lijst met concurrenten om te volgen als die bestaat, plus openbare bronnen. Gegevens over gewonnen en verloren deals uit HubSpot als dat gekoppeld is; dat is het scherpste signaal dat er is, en het is niet openbaar.

**Uit:** wat er in de markt veranderde, welke concurrenten opduiken bij verloren deals, en waar de vraag naartoe beweegt. Waargenomen feiten en conclusies altijd apart gelabeld.

**Goedkeuringsmoment:** laat de ondernemer de verkenning zien en vraag of die verandert wie je benadert. Eén vraag. Is er niets wezenlijks veranderd, zeg dat dan in drie regels en ga door: een rustige markt is een geldig antwoord en houdt de keten niet op.

## Stap 2: de lijst maken (lead-finder)

Start de werkwijze van de skill `lead-finder` en geef de context uit stap 1 mee als input voor de doelgroep.

**In:** het echte klantenbestand van de ondernemer uit het boekhoudpakket (Digibloq, Moneybird, Xero of Zoho Books via de koppeling; Exact Online of e-Boekhouden via een export), HubSpot of een geüploade CSV, plus de marktverkenning. Het ideale klantprofiel wordt afgeleid uit wie echt betaalt, nooit in het algemeen gevraagd.

**Uit:** 40 tot 60 gerangschikte bedrijven met een persoon met naam, een reden om te bellen, een score voor fit, signaal en bereikbaarheid, en de rechtsvorm met de grondslag om te benaderen. Afgeleide contacten gemarkeerd als afgeleid.

**Goedkeuringsmoment:** de ondernemer krijgt één correctieronde op het profiel voordat de lijst gemaakt wordt ("ja, maar niet die onder de 10 medewerkers" is meer waard dan elke verrijking). Daarna keurt hij de lijst goed voordat er tekst geschreven wordt.

**Goedkeuringsmoment:** de lijst in HubSpot zetten heeft een eigen ja nodig, met het aantal contacten en bedrijven erbij. Nee zeggen is prima; de XLSX is dan het resultaat.

## Stap 3: de berichten schrijven (outreach-composer)

Start de werkwijze van de skill `outreach-composer` op de goedgekeurde lijst.

**In:** de gerangschikte potentiële klanten met hun redenen, plus het gedeelde schrijfstijlprofiel. Bestaat er geen profiel, dan wordt het eerst opgebouwd uit 15 tot 30 eigen verstuurde mails van de ondernemer, voordat er een woord geschreven wordt.

**Uit:** per potentiële klant een onderbouwde reeks: eerste bericht onder 120 woorden, elk contactmoment met een nieuwe reden van bestaan, door de robottoets gehaald voordat de ondernemer het ziet, en bij koude mail aan een bedrijf een afmeldzin.

**Goedkeuringsmoment:** de ondernemer leest bericht 1 volledig en scant de vorm van de rest, en past aan. Reken op aanpassingen. Elke correctie gaat terug in het schrijfstijlprofiel, zodat hij niet twee keer nodig is.

**Goedkeuringsmoment:** versturen heeft een uitdrukkelijk ja nodig voor die specifieke lijst, met hoeveel berichten, aan wie, volgens welk schema en vanaf welk account. Goedkeuring voor bericht 1 is geen goedkeuring voor de opvolging; bevestig die apart of laat ze als concept staan.

**Goedkeuringsmoment:** potentiële klanten van wie het mailadres afgeleid is in plaats van geverifieerd, worden gemarkeerd en als eigen groep goedgekeurd. Veel bounces schaden het verzenddomein van de ondernemer maandenlang, en die schade raakt ook zijn echte klantmail.

**Goedkeuringsmoment:** eenmanszaken, vof's, zzp'ers en consumenten zonder toestemming, contacten met een afmelding, en contacten met een onbekende rechtsvorm krijgen geen koude mail. Ze worden apart getoond met de reden (`../outreach-composer/reference/koude-acquisitie.md`).

Zonder mailkoppeling loopt alles als concept, opgemaakt om overal te plakken.

## Stap 4: vastleggen (crm-autopilot)

Start de werkwijze van de skill `crm-autopilot` in de stand voor vastleggen.

**In:** elk contactmoment dat verstuurd of klaargezet is, met wie, wanneer en waar het in de reeks zit. Ook afmeldingen en bezwaren die binnenkwamen.

**Uit:** activiteit vastgelegd bij het juiste contact en de juiste deal, een volgende stap met datum bij elke open rij, en de stille contacten naar boven gehaald voor de volgende ronde.

**Goedkeuringsmoment:** schrijven in het CRM wordt goedgekeurd. Het aanmaken van een contact wordt aangekondigd voordat het gebeurt. Dealfase en bedrag worden voorgesteld, nooit geschreven. Er wordt nooit iets verwijderd.

Zonder CRM gaat het logboek naar de eenvoudige spreadsheet, zodat de volgende ronde weet wie al benaderd is en wie zich heeft afgemeld. Iemand twee keer met dezelfde opening benaderen is een zichtbare, te vermijden fout.

## Goedkeuringsmomenten (moeten blijven staan)

- Er gaan geen berichten weg zonder uitdrukkelijke goedkeuring per lijst; tot die tijd zijn het concepten.
- Afgeleide contacten worden gemarkeerd en apart van geverifieerde goedgekeurd.
- Geen koude mail aan wie dat volgens de Telecommunicatiewet niet mag, en nooit aan wie zich heeft afgemeld.
- Niet schrijven in het CRM zonder een ja, en geen deal aanmaken zonder dat erom gevraagd is.
- Geen verzonnen mailadres, telefoonnummer of feit over een concurrent komt in een stap van de keten.
- Werkt een koppeling niet (Apollo, HubSpot, de mailkoppeling), noem hem dan en vraag of je het opnieuw probeert, terugvalt op bestanden, of stopt.

## Wat je niet doet

- **Sla de marktstap niet over om sneller bij de lijst te zijn.** Die maakt de redenen in elke rij concreet in plaats van algemeen.
- **Vul de lijst niet op.** Veertig onderzochte rijen die Ruud Bosman echt belt, winnen van vijfhonderd geschraapte waar hij op afhaakt.
- **Zet geen bedrijfsnaam in een sjabloon om het dan personalisatie te noemen.** Kan het bericht met twee woorden anders naar iedereen, dan is het niet klaar.
- **Zie één goedkeuring niet als goedkeuring voor de keten.** De lijst, de tekst, het versturen en het schrijven in het CRM zijn vier aparte beslissingen.
- **Stuur niet naar afgeleide adressen in dezelfde lijst als geverifieerde.**
- **Zie een ontbrekende Apollo-koppeling niet als blokkade.** Onderzoek op internet plus een klantenexport is een bedoelde route.

## Uitvoer

**Lever het pijplijnpakket volgens de opgeslagen uitvoervoorkeur van de ondernemer, nooit standaard als markdownbestand.** Kijk naar `Output preference` in het blok `## Business context` (regel uit de gedeelde stijlgids, `../../shared/artifact-style.md`):

- **Visuele pagina (de standaard):** maak de ronde als HTML-pagina in de huisstijl: gevonden, klaargezette en verstuurde potentiële klanten als kengetaltegels, de lijst als rijen met de reden per rij, en een label "afgeleid" of "niet mailen" waar dat van toepassing is. **Elk klaargezet bericht is een kopieerblok**, zodat de ondernemer het kan kopiëren en zelf versturen.
- **Voorkeur docx / md / notion / canva:** lever dezelfde inhoud in die vorm: een DOCX- of markdownbestand, een Notion-pagina via de koppeling (met naam van de bestemming, nooit overschrijven), of een Canva-document via de Canva-koppeling (elke ronde een nieuw ontwerp met de datum in de naam; tabellen worden lijsten). Val terug op de visuele pagina als Notion of Canva niet gekoppeld is, en zeg dat dat de reden is.
- **Beste voor de skill:** gebruik de visuele pagina; deze uitvoer is een lijst waarmee de ondernemer werkt, geen lopende tekst.

Sluit af met een samenvatting van één alinea: wat de marktverkenning zei, hoeveel potentiële klanten op de lijst kwamen en hoe die gemaakt is, hoeveel berichten klaargezet tegenover verstuurd en aan wie, wie er om wettelijke redenen niet gemaild is, wat er in het CRM is gezet, en wat nog op de ondernemer wacht.

Daarna één korte afsluiting: de pijplijn is gevuld en elk contactmoment is vastgelegd. De logische volgende stap is "leads worden koud": `speed-to-lead` pakt de antwoorden en nieuwe aanvragen die deze berichten opleveren op voordat ze afkoelen. Ook dichtbij: "haal stille klanten terug" (`/reactivate`) voor de klanten die al weg zijn, en "werkt mijn marketing" (`growth-pulse`) om te zien of de inzet op de pijplijn in de cijfers terugkomt. Bied er hooguit drie aan, en sla over wat de ondernemer deze sessie al heeft afgewezen.

## Een tool gebruiken die hier niet staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de ondernemer dat deze werkwijze een tool gebruikt die niet gekoppeld of genoemd is, bied dan `build-connector` aan: die kijkt eerst in de koppelingenlijst en koppelt anders via Zapier, nooit met zelfgebouwde code tegen een kale API. Zodra de koppeling bestaat, doet de tool mee als elke andere optionele koppeling, met dezelfde goedkeuringsmomenten.
