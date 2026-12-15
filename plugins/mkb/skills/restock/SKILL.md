---
name: restock
description: Maakt van wat echt verkoopt een bestelbesluit en brengt het helemaal tot in de administratie. Berekent per artikel de verkoopsnelheid en een voorzichtige datum waarop het op is, bepaalt de bestelhoeveelheid, zet de inkooporder en de mail aan de leverancier klaar, en legt daarna een vastlegging klaar zodat de inkoopfactuur bij binnenkomst tegen de inkooporder kan worden gecontroleerd. Laat ook zien waar geld stilstaat, zodat incourante voorraad wordt opgeruimd in plaats van bijbesteld. Draait op Shopify of een geüploade CSV, en wordt rijker met een boekhoudpakket, Gmail en Google Agenda. Er wordt geen inkooporder verstuurd en geen leverancier gemaild zonder goedkeuring. Gebruik als de ondernemer zegt "wat moet ik bijbestellen", "raak ik iets kwijt", "bestel bij", "de filters zijn steeds op", "maak een inkooporder voor mijn leverancier" of "hoeveel geld staat er in het magazijn".
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Bijbestellen

Koppel twee skills zodat bijbestellen eindigt in de administratie en niet in een vergeten mail: `inventory-planner` beslist wat er gekocht wordt, `ap-processor` legt klaar wat het gaat kosten.

Het gat dat dit dicht is klein en duur. Het bijbestellen wordt uitgezocht, de inkooporder wordt gemaakt, de mail gaat weg, en daarna wordt nergens iets vastgelegd. Komt de factuur zes weken later binnen, dan weet niemand of prijs en aantal klopten.

Bedragen zijn inkoopbedragen exclusief btw, in euro, tenzij de bron iets anders geeft (`../../shared/currency-and-locale.md`).

## Stap 1: bepaal wat er gekocht wordt (inventory-planner)

Roep `inventory-planner` aan.

- **Erin:** verkoopgeschiedenis en voorraad uit Shopify, of een geüploade CSV met beide (andere kassa- of voorraadsystemen via `build-connector` of een export).
- **Eruit:** snelheid over 7 en 28 dagen per artikel, voorzichtige datums waarop het op is, een bestelling voor 60 dagen met bedragen in euro, en een aparte lijst met langzame lopers.

`inventory-planner` doet alle berekeningen: de twee periodes, het omgaan met verstoringen, de vergelijking met de levertijd, de regel voor seizoensinvloed. Doe daar hier niets van over.

Twee van die regels zijn belangrijk genoeg om in de keten te noemen:

- **Artikelen zonder verkoop zijn nooit kandidaten om bij te bestellen.** Ze komen door als langzame lopers, met het geld dat erin vastzit. Geen verkoop betekent stoppen met kopen, niet meer kopen.
- **Een periode zonder voorraad is geen nul vraag.** Het is onderdrukte vraag, en wie het als nul behandelt, bestelt het artikel voor altijd te weinig.

**Goedkeuringsmoment: de inkooplijst.** Laat het totaalbedrag en het aantal artikelen dat bijna op is zien voordat er iets wordt klaargezet. De ondernemer keurt de lijst goed, schrapt erin of past aantallen aan. Elke regel heeft snelheid, dagen voorraad, levertijd, aantal en bedrag, zodat het besluit een minuut kost in plaats van alles opnieuw uit te rekenen.

## Stap 2: zet de inkooporder en de mail aan de leverancier klaar (inventory-planner)

Voor de goedgekeurde regels maakt `inventory-planner` per leverancier een inkooporder en de mail die erbij hoort, in de stem van de ondernemer.

**Goedkeuringsmoment: beide wachten op een uitdrukkelijk ja, los van stap 1.** De inkooplijst goedkeuren is het eens worden over wat er besteld wordt. De inkooporder versturen legt het geld vast en zet de relatie met de leverancier in. Noem leverancier, regels en totaal voordat je het vraagt.

Is er geen mailkoppeling (Gmail, of Microsoft 365 via `build-connector`), dan zijn de inkooporder en de mail bestanden die de ondernemer zelf verstuurt. Dat is een volledige uitkomst.

## Stap 3: laat een vastlegging achter waartegen de factuur straks kan worden gecontroleerd

Hier gebeuren twee verschillende dingen, en het telt welke skill waarvan eigenaar is.

**`inventory-planner` bewaart de inkooporder zelf.** De goedgekeurde inkooporder is zijn document: leverancier, regels, aantallen, prijzen, verwachte datum. Hij wordt bewaard en in stap 2 aan de ondernemer gegeven, en dat is het record van wat er besteld is.

**`ap-processor` krijgt de voorgeboekte notitie, niet de inkooporder.** Geef hem de leverancier, het ordernummer, het totaal, de verwachte datum, en de grootboekrekening, kostenplaats en het project waar de uitgave bij hoort. `ap-processor` maakt geen inkooporders in het boekhoudpakket aan; hij leest ze als er een factuur binnenkomt, voor de drieweg-controle van factuur tegen inkooporder tegen ontvangstbon. Wat hij uit deze stap nodig heeft, is een voorgeboekte vastlegging op de plek waar die controle gaat zoeken.

- **Erin:** leverancier, ordernummer, totaal, verwachte datum en de boekingsgegevens.
- **Eruit:** een voorgeboekte notitie bij de leverancier, zodat bij binnenkomst van de factuur over zes weken prijs en aantal kunnen worden vergeleken met wat echt is goedgekeurd.

**Goedkeuringsmoment: de boekingsgegevens.** Dit is het eigen goedkeuringsmoment van `ap-processor` en het geldt hier ook. Er wordt niets in het boekhoudpakket geschreven tot de ondernemer ja zegt, en wat er wordt vastgelegd, is hooguit een inkoopfactuur in concept en nooit een betaling. Controleer in de toollijst van de gekoppelde server of die schrijfactie bestaat; Digibloq is in de eerste versie alleen lezen (`../../shared/boekhoudpakket-valkuilen.md`). **In deze opdracht beweegt er helemaal geen geld**: betalen voor wat binnenkomt, is `/pay-the-bills`.

Is de boeking bij een nieuwe leverancier onzeker, dan vraagt `ap-processor` het in plaats van te gokken, ook het btw-tarief. Eén vraag nu is beter dan een jaar verkeerd geboekt.

Zonder koppeling met een boekhoudpakket komt de voorgeboekte notitie als importbestand en samenvatting naast de inkooporder. De drieweg-controle gebeurt later nog steeds, met de hand, tegen een vastlegging die bestaat.

## Stap 4: maak er een ritme van

Ruud Okkerse runt Installatiebedrijf Okkerse (verzonnen) met een schap onderdelen dat hij bekijkt als er iets ontbreekt, en dat is altijd te laat. Is Google Agenda gekoppeld, bied dan één keer aan (na een bijbestelronde die de ondernemer nuttig vond) om een terugkerend blok in de agenda te zetten voor het bestelbesluit.

Dit werkt veel beter als ritme dan als brandoefening. Bied het één keer aan. Bij een nee of bij stilte laat je het los.

## Terugvalroute

Een verkoop-CSV plus een voorraadtelling is volledig ondersteunde invoer. Veel bedrijven tellen met een klembord, en dat zijn gewone gegevens. Snelheid, datums waarop het op is, bestelhoeveelheden, de inkooporder en de mail aan de leverancier komen er precies zo uit. De vastlegging in de administratie wordt een importbestand.

## Wat je niet doet

- **Verstuur geen inkooporder of mail aan een leverancier zonder goedkeuring.** Het een kost geld, het ander goodwill.
- **Behandel goedkeuring van de inkooplijst niet als goedkeuring om te versturen.** Twee momenten, twee beslissingen.
- **Bestel geen artikel zonder verkoop bij.**
- **Bepaal geen bestelhoeveelheid zonder af te trekken wat al onderweg is.** Een langzaam artikel dubbel bestellen begraaft jarenlang geld.
- **Verzin geen snelheid, levertijd of datum waarop iets op is.** Te weinig geschiedenis wordt per artikel gemeld.
- **Betaal hier niets.** Inkooporders worden klaargezet, niet betaald. Betalen is `/pay-the-bills`.
- **Meld geen stuks zonder euro's.** De ondernemer beslist over geld, niet over stuks.

## Uitvoer

**Lever het bestelplan volgens de opgeslagen uitvoervoorkeur van de ondernemer, nooit standaard als markdownbestand.** Kijk naar `Output preference` in het blok `## Business context` (regel uit de gedeelde stijlgids, `../../shared/artifact-style.md`):

- **Visuele pagina (de standaard):** maak het plan als HTML-pagina in de huisstijl: het totaal dat wordt vastgelegd als kerncijfer bovenaan in euro, elk artikel als rij met snelheid, datum waarop het op is en bestelhoeveelheid in tabelcijfers, en een label bij alles wat al onderweg is. De inkooporders en een eventueel importbestand gaan mee als werkbestanden, niet als tweede product.
- **Voorkeur docx, md, notion of canva:** lever dezelfde inhoud in die vorm: een DOCX- of markdownbestand, een Notion-pagina via de koppeling (op een genoemde plek, nooit overschrijven), of een Canva Doc via de Canva-koppeling (elke ronde een nieuw ontwerp, met de datum in de naam; tabellen worden lijsten); val terug op de visuele pagina als Notion of Canva niet gekoppeld is, en zeg dat dat de reden is.
- **Best for skill:** gebruik de visuele pagina; deze uitvoer is een inkoopbesluit, geen lopende tekst.

## Na de ronde

De inkooporders zijn weg en er ligt een voorgeboekte vastlegging klaar om de facturen tegen te controleren. Komen die facturen binnen, dan is de logische volgende stap "betaal de rekeningen": `/pay-the-bills` doet de controle, de liquiditeitscheck en het goedkeuringsmoment voor betaling. Ook dichtbij: "hoe staat het met mijn geld de komende weken" (`cash-flow-snapshot`) om te zien wat de vastgelegde bestellingen doen met de komende 60 dagen, en "sluit de maand af" (`/close-month`) als de periode eindigt. Bied hooguit drie aan, en sla over wat de ondernemer eerder in deze sessie heeft afgeslagen.

## Een tool gebruiken die er niet bij staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de ondernemer dat deze werkwijze een tool gebruikt die niet gekoppeld is of hier niet staat, bied dan `build-connector` aan: die kijkt eerst in de koppelingenlijst en koppelt anders via Zapier, nooit met zelfgebouwde code tegen een kale API. Bestaat de koppeling eenmaal, dan doet de tool mee als elke andere optionele koppeling, onder dezelfde goedkeuringsmomenten.
