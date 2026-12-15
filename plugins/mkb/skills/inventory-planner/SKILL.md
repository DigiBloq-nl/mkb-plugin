---
name: inventory-planner
description: >
  Rekent uit wat je moet bijbestellen en wanneer, op basis van wat echt
  verkoopt: haalt verkoopgeschiedenis en voorraad op uit Shopify of een
  geüploade CSV (andere kassa- of voorraadsystemen via build-connector of een
  export), berekent per artikel de verkoopsnelheid over 7 en 28 dagen,
  voorspelt voorzichtig wanneer elk artikel op is, bepaalt een
  bestelhoeveelheid voor 60 dagen en zet de inkooporders en mails aan
  leveranciers klaar. Laat ook zien waar geld stilstaat: te veel voorraad,
  incourante voorraad en artikelen die niet verkopen, gemeld als langzame
  lopers om op te ruimen. Seizoensinvloed alleen als de geschiedenis het
  draagt. Niets wordt besteld of gemaild zonder goedkeuring. Pak dit zodra het
  over voorraad gaat: "wat moet ik bijbestellen", "raak ik iets kwijt", "de
  filters zijn steeds op", "hoeveel geld staat er in het magazijn", "wat loopt
  er niet" of "maak een inkooporder voor mijn leverancier".
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Voorraad plannen

Koop wat verkoopt, voordat het op is, en stop met kopen wat niet verkoopt.

Voorraad is geld dat de ondernemer al heeft uitgegeven. Er gaan twee dingen mis: het artikel waarvoor klanten kwamen is op, of er staat een pallet van iets wat niemand wil. Beide zijn ruim van tevoren te zien in de verkoopgeschiedenis, en daar kijkt deze skill naar.

Bedragen in de uitvoer zijn inkoopbedragen exclusief btw, in euro, tenzij de bron iets anders geeft (`../../shared/currency-and-locale.md`).

## Stap 1: haal verkoop en voorraad op

**Voorkeur:** Shopify voor verkoop en voorraadniveaus. Een ander kassasysteem of ERP (bijvoorbeeld Lightspeed, Square, NetSuite of Exact Online) werkt op dezelfde manier via `build-connector` of een export.

**Terugvalroute, volledig ondersteund:** een CSV met verkoopgeschiedenis plus een telling van de voorraad. Twee bestanden, of één met beide. Deze route werkt zonder een enkele koppeling en geeft dezelfde uitkomst. Veel bedrijven tellen met een klembord, en dat is gewone invoer.

Per artikel heb je nodig: artikelnummer (SKU), naam, verkochte aantallen per datum, huidige voorraad, inkoopprijs, verkoopprijs, leverancier en levertijd als die bekend is. Een ontbrekende levertijd vraag je één keer en onthoud je; zie `reference/data_sources.md`.

**Zeg van wanneer de telling is.** Een voorraadcijfer van twee weken oud levert een datum op waarop het artikel op is die twee weken verkeerd is.

## Stap 2: bereken de verkoopsnelheid, over beide periodes

Bereken voor elk artikel:

- **Snelheid over 7 dagen**: stuks per dag in de afgelopen week. Vangt wat er nu gebeurt.
- **Snelheid over 28 dagen**: stuks per dag over vier weken. De stabiele basis.

Beide tellen, en een verschil tussen de twee is informatie. Een artikel dat deze week drie keer zo hard gaat als het 28-dagengemiddelde, is in opkomst of had één grote bestelling, en die vragen een andere reactie. `reference/velocity_and_reorder.md` legt uit hoe je ze uit elkaar houdt.

Haal eenmalige verstoringen uit de basis als je ze kunt herkennen: één grote zakelijke bestelling, een teruggestuurde partij, een periode waarin het artikel op was en niet kon verkopen. **Een periode zonder verkoop omdat er geen voorraad was, is geen periode zonder vraag**, en wie dat als nul behandelt, bestelt dat artikel voor altijd te weinig.

## Stap 3: voorspel voorzichtig wanneer het op is

De datum waarop het op is, is de voorraad gedeeld door de dagsnelheid die je het minst vertrouwt: de hoogste van de twee periodes. Te vroeg is goedkoop; te laat kost de verkoop.

Vergelijk dat met de levertijd. Waar het om gaat is niet wanneer het op is, maar of er nog tijd is om te bestellen:

- **Te laat**: de levertijd is langer dan de dagen voorraad. Het raakt hoe dan ook op. Zeg dat gewoon.
- **Nu bestellen**: de voorraad valt binnen de levertijd plus een veiligheidsmarge.
- **Binnenkort bestellen**: ruim genoeg, maar mee in de volgende ronde.
- **Goed**: niets doen.

**Noem nooit een datum waarop een artikel op is als er geen betrouwbare snelheid is.** Nieuwe artikelen met twee weken geschiedenis en artikelen waarvan de verkoop werd onderbroken, worden met naam gemeld als "te weinig geschiedenis".

## Stap 4: bepaal de bestelhoeveelheid

Het standaarddoel is **60 dagen voorraad plus de levertijd**, berekend op de **28-dagensnelheid**, niet op de snelste van de twee. De voorraad moet meegaan vanaf de dag dat hij binnenkomt tot de volgende bestelling binnenkomt; laat je de levertijd weg, dan kom je elke ronde precies zoveel dagen tekort. Pas daarna aan voor verpakkingseenheid, minimale bestelhoeveelheid en wat al besteld is.

De twee snelheden doen verschillend werk en beide staan op de regel: de hoogste zegt wanneer het op is, de 28-dagensnelheid zegt hoeveel je koopt. Een bestelling voor 60 dagen baseren op een piek van één week is hoe geld in een pallet belandt.

Bepaal nooit een bestelhoeveelheid zonder af te trekken wat al onderweg is. Een langzaam artikel twee keer bestellen is hoe een bedrijf voor drie jaar voorraad krijgt.

Rond af op de verpakkingseenheid van de leverancier en zeg welke kant je op afrondde. Laat bij elk voorstel het bedrag in euro zien: de ondernemer beslist over geld, niet over stuks.

## Stap 5: wat niet beweegt

Artikelen zonder verkoop en heel langzame artikelen staan op een aparte lijst met een apart doel. **Het zijn nooit kandidaten om bij te bestellen.**

- **Geen verkoop**: geen stuks in 28 dagen. Meld als langzame loper met het geld dat erin vastzit. **Bereken hier nooit dagen voorraad voor**: er verkoopt niets, dus er raakt niets op, en het getal is dan een fout of onzin. De enige uitzondering is een artikel binnen een seizoen dat de ondernemer heeft genoemd; dat komt op een volglijst met datum in plaats van op de opruimlijst.
- **Te veel voorraad**: meer dan 120 dagen voorraad. Meld de overtollige stuks en het bedrag.
- **Incourant**: 90 dagen geen beweging. Stel opruimen, bundelen of afprijzen voor.

Tel het geld op dat hierin stilstaat. Dat bedrag is meestal het meest verrassende getal in het hele overzicht, en vaak het nuttigste.

## Stap 6: seizoensinvloed alleen als de geschiedenis het draagt

Met minstens een jaar geschiedenis vergelijk je de komende periode met dezelfde periode vorig jaar en pas je aan.

**Met minder dan een jaar zeg je dat en pas je niets aan.** Een seizoensfactor verzonnen uit negen maanden gegevens is een gok in een net pak. Vraag het de ondernemer: die kent het eigen seizoen beter dan een korte geschiedenis. `reference/seasonality.md` behandelt beide routes, ook vaste momenten als de bouwvak en feestdagen.

## Stap 7: presenteer de inkooplijst

Begin met het totaalbedrag en het aantal artikelen dat op het punt staat op te raken. Daarna: nu bestellen, binnenkort bestellen, langzame lopers, en alles met te weinig geschiedenis om te beoordelen.

Elke regel heeft de getallen erachter: snelheid, dagen voorraad, levertijd, aantal, bedrag. Een ondernemer die de redenering ziet, keurt in een minuut goed; een die hem niet ziet, rekent alles met de hand opnieuw uit.

Maak de inkooplijst als HTML-pagina (artifact) in de huisstijl (`../../shared/artifact-style.md`): een tabel gesorteerd op de datum waarop het op is, met cijfers in monospace tabelcijfers, statuslabels voor urgentie (nu bestellen, binnenkort bestellen, goed, te laat), een bestelpaneel met aantallen en totaalbedragen, en een deel met langzame lopers en het geld dat erin vastzit. De samenvatting in de chat blijft: de pagina is het volledige beeld, niet het enige.

## Stap 8: inkooporders en mails aan leveranciers, met goedkeuring

Inkooporders leggen geld vast en mails aan leveranciers gaan weg onder de naam van de ondernemer, dus beide wachten op een uitdrukkelijk ja.

Noem leverancier, regels en totaal voordat je het vraagt. Schrijf de mail aan de leverancier in de stem van de ondernemer volgens [het gedeelde stemprofiel](../../shared/voice-profile.md). **Bestaat er nog geen profiel, volg dan de aanwijzing in dat bestand voor als er geen voorbeeld is**: vraag drie mails die de ondernemer al eens aan een leverancier stuurde. Wil die dat liever niet, schrijf de mail dan gewoon en neutraal en zeg dat hij niet in de eigen stem is. Verzin nooit een persoonlijkheid voor iemands relatie met een leverancier.

Is Google Agenda gekoppeld, bied dan een terugkerend blok aan voor het bestelbesluit: dit werkt veel beter als ritme dan als brandoefening. De goedgekeurde inkooporder blijft hier: deze skill is er eigenaar van. Is een boekhoudpakket gekoppeld dat inkooporders kan vastleggen (controleer dat in de toollijst van de server; Digibloq is in de eerste versie alleen lezen), geef `ap-processor` dan per order de gegevens (leverancier, ordernummer, totaal, verwachte datum, en grootboekrekening, kostenplaats en project), zodat de inkoopfactuur bij binnenkomst kan worden gematcht met een echte order. `ap-processor` leest inkooporders; hij maakt ze niet aan.

## Afsluitend aanbod

Sluit af met één regel over wat er is besloten: het totaal om in te kopen en de artikelen die bijna op zijn. Bied dan de meest zinvolle volgende stap aan met de exacte zin die hem start: "bestel bij" (`/restock`) als de ondernemer de inkooporders van begin tot eind klaargezet en verstuurd wil hebben. Hooguit twee andere uit de tabel van de router, zoals "hoe staat het met mijn geld de komende weken" (`cash-flow-snapshot`) of "betaal de rekeningen" (`/pay-the-bills`). Maximaal drie, en herhaal nooit een aanbod dat de ondernemer eerder in deze sessie afsloeg.

## Wat je niet doet

- **Verzin geen snelheid, levertijd of datum waarop iets op is.** Te weinig geschiedenis wordt per artikel gemeld, niet weggepoetst.
- **Behandel een periode zonder voorraad niet als nul vraag.** Het is onderdrukte vraag en het vertekent alles erna.
- **Stel nooit voor een artikel zonder verkoop bij te bestellen.** Geen verkoop betekent stoppen met kopen, niet meer kopen.
- **Bepaal geen bestelhoeveelheid zonder af te trekken wat al onderweg is.**
- **Pas geen seizoensinvloed toe zonder een jaar geschiedenis.** Vraag het de ondernemer.
- **Verstuur geen inkooporder of mail aan een leverancier zonder goedkeuring.** Beide kosten geld of goodwill.
- **Meld geen stuks zonder euro's.** De ondernemer denkt in geld.

## Referentiebestanden

- `reference/data_sources.md`: Shopify, andere systemen via een export, en de CSV-route, met de verplichte velden
- `reference/velocity_and_reorder.md`: de berekening over 7 en 28 dagen, omgaan met verstoringen, en de bestelhoeveelheid
- `reference/seasonality.md`: wanneer je aanpast, wanneer je vraagt, en hoe je zegt welke van de twee je deed
- `reference/po_drafting.md`: opbouw van een inkooporder en de mail aan de leverancier
- `reference/gotchas.md`: de fouten waardoor een bestseller opraakt of geld in een pallet verdwijnt

## Een tool gebruiken die er niet bij staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de ondernemer dat deze werkwijze een tool gebruikt die niet gekoppeld is of hier niet staat, bied dan `build-connector` aan: die kijkt eerst in de koppelingenlijst en koppelt anders via Zapier, nooit met zelfgebouwde code tegen een kale API. Bestaat de koppeling eenmaal, dan doet de tool mee als elke andere optionele koppeling, onder dezelfde goedkeuringsmomenten.
