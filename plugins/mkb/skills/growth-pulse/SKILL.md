---
name: growth-pulse
description: >
  Beantwoordt één vraag voor een mkb-ondernemer: werkt de groeimotor echt?
  Haalt uit wat er gekoppeld is de omzetlijn per kanaal, de conversie door de
  verkooptrechter, het rendement van campagnes, de best en slechtst lopende
  producten en wat klanten vinden, en sluit af met de drie groeiacties die deze
  week de moeite waard zijn. De groeitegenhanger van business-pulse, die de
  financiële kant dekt. Gebruik dit zodra de ondernemer vraagt hoe marketing of
  verkoop presteert, of een campagne iets opleverde, waar leads vandaan komen,
  waarom de pijplijn stokt of welke producten lopen, of iets zegt als "werkt mijn
  marketing", "groeicheck", "hoe staat de trechter ervoor", "hoeveel leads
  kwamen er binnen" of "waar moet ik volgende maand mijn geld in steken". Gebruik
  het ook als de ondernemer één kanaal noemt in plaats van groei in het algemeen.
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Groeipuls

Eén pagina die zegt of de groeimotor werkt, en wat je er deze week aan doet.

Ondernemers vertellen dat ze getallen uit drie overzichten halen en dan zelf het verhaal moeten zoeken. Dat verhaal is hier het product, niet de overzichten.

## Stap 1: haal alles tegelijk op

Doe alle aanroepen naar koppelingen in één ronde. Zie `reference/data_sources.md` voor welke maatstaf uit welke tool komt. Na elkaar ophalen maakt hiervan een wachttijd waar niemand twee keer op wacht.

- **HubSpot**: deals per fase, nieuwe contacten, leadbron, winratio, doorlooptijd, vastgelopen deals
- **PayPal, Stripe**: omzetlijn, aantal transacties, terugbetalingen
- **Shopify**: bestellingen, omzet per SKU, percentage herhaalaankopen
- **Boekhoudpakket** (Digibloq, Moneybird, Xero, Zoho Books; Exact Online via `build-connector`, e-Boekhouden via een export): gefactureerde omzet, het getal waar de administratie mee instemt
- **Advertentieplatforms** (Meta, Google Ads, TikTok): uitgaven, vertoningen, klikken, resultaten en kosten per resultaat per campagne over de laatste 7 dagen tegenover de 7 dagen daarvoor, via een Zapier-koppeling die met `build-connector` is gebouwd, of uit een CSV-export, zodat betaalde uitgaven naast de verkoop staan die ze zeggen op te leveren
- **Mailprogramma voor nieuwsbrieven** (Mailchimp, Laposta en dergelijke; via `build-connector` of een export): resultaten per campagne, webwinkelresultaten en groei van het adressenbestand, met omzettoeschrijving per campagne waar het programma die geeft
- **Gmail** (Outlook of Microsoft 365 via `build-connector`): aantal binnenkomende aanvragen en reactietijden
- **Openbare reviews** (Google, Kiyoh, Trustpilot en andere): recente scores en reviewteksten, via onderzoek op het web

Geeft een bron een fout of ontbreekt hij, noteer dat en ga door. Deze skill is gemaakt om met één koppeling iets nuttigs te zeggen en met zes iets uitstekends.

**Nul koppelingen is een volwaardige route.** Vraag om exports (een export van CRM-deals, een omzetrapport, een CSV met advertentieresultaten) en bouw dezelfde puls uit bestanden. Zeg het eerlijk in plaats van te blijven hangen.

## Stap 2: bereken de vijf weergaven

Lees `reference/thresholds.md` voor de grenswaarden. Bereken elke weergave en geef haar een status.

1. **Kanaallijn**: omzet per kanaal deze periode tegenover de vorige, en tegenover dezelfde periode vorig jaar als die er is
2. **Trechterconversie**: leads binnen, gekwalificeerd, kansen, gewonnen; de conversie tussen elke stap en waar de grootste uitval zit
3. **Campagnerendement**: uitgaven tegenover toegeschreven omzet per campagne, en kosten per lead
4. **Productresultaten**: top drie en onderste drie op omzet en op groei
5. **Klantgevoel**: recente reviewscores, terugkerende thema's in reviews, geschillen, signalen dat klanten weglopen

Een weergave zonder gegevens krijgt "n.v.t." en wordt in de bijlage genoemd. Ze verdwijnt niet stilletjes.

## Stap 3: vind het echte verhaal

Hier verdient de skill zijn plek. Vijf weergaven op zich zijn nog steeds een overzicht. Het werk is ze met elkaar te verbinden.

De verbanden die het meest tellen:

- **Uitgaven stijgen terwijl de kosten per lead stijgen**: het kanaal raakt verzadigd, het groeit niet
- **Veel leads met een dalende winratio**: wijst naar de kwaliteit van leads of de reactiesnelheid, niet naar marketing
- **Eén product draagt de hele lijn**: de groei is kwetsbaarder dan het totaal doet vermoeden
- **Klantgevoel daalt terwijl de omzet gelijk blijft**: de vroege waarschuwing die twee maanden later in de omzet zichtbaar wordt
- **Een fase waar de trechter scherp uitvalt**: is meestal meer waard dan welke nieuwe campagne ook

Zoek de ene zin die de periode verklaart. Begin daarmee.

## Stap 4: schrijf de drie acties

Elke puls eindigt met precies drie acties. Geen vijf, geen lijst van alles wat opviel.

Elke actie heeft drie dingen nodig, anders is het geen actie:

- **Wat te doen**: specifiek genoeg om vandaag te beginnen
- **Waarom**: het getal uit deze puls dat het rechtvaardigt
- **Wat het waard is**: de ruwe omvang van de kans of het risico, in euro's

Rangschik ze op de grootte van het effect, niet op gemak. Wat makkelijk is, kan de ondernemer zelf beslissen; wat groot is, kan alleen deze puls hem vertellen.

Is het eerlijke antwoord dat er niets hoeft te veranderen, zeg dat dan. Een puls die elke week drie acties verzint, leert de ondernemer ze te negeren.

## Stap 5: opstellen

Gebruik precies de opbouw in `reference/output_template.md`. Neem alleen onderdelen op met echte gegevens.

Schrijfregels:

- Getallen voorop, woorden erachter. Niet "betaalde social deed het goed" maar "betaalde social leverde 41 leads op voor € 18 per stuk, vorige maand € 31".
- Elk getal heeft zijn vergelijking. Een getal zonder ijkpunt is een gemiste les.
- Noem de specifieke campagne, het product, het kanaal of de klant. "Sommige campagnes bleven achter" is onbruikbaar.
- Geen marketingjargon dat de ondernemer zelf niet gebruikt. Niet "snelheid bovenin de trechter" maar "hoeveel nieuwe leads er binnenkwamen en hoe snel".
- Heeft een onderdeel niets wat het zeggen waard is, schrijf dan "Geen wezenlijke verandering" en ga door.
- Bedragen in euro, Nederlandse notatie (`€ 1.234,56`), datums als dd-mm-jjjj.

## Stap 6: lever de pulspagina

Lever naast de puls in de chat (aanvullend, nooit ter vervanging) de volledige puls in de vorm die de ondernemer heeft vastgelegd, nooit standaard als markdownbestand. Kijk naar `Output preference` in het blok `## Business context` (regel uit de gedeelde stijlgids, `../../shared/artifact-style.md`):

- **Visueel artifact (de standaard):** toon de puls als HTML-pagina in de huisstijl. Elk van de vijf weergaven krijgt een paneel; omzetlijn, kosten per lead en winratio zijn tegels met hun vergelijking als contextregel; campagnerendement en productresultaten zijn tabellen met uitgaven- en omzetkolommen in tabular-nums; de status van elke weergave wordt een statuslabel (goed, letop, kritiek, of n.v.t. als platte tekst); de drie acties sluiten de pagina af in een eigen paneel, gerangschikt.
- **Voorkeur docx / md / notion / canva:** lever dezelfde inhoud in die vorm: een DOCX- of markdownbestand, een Notion-pagina via de koppeling (benoemde bestemming, nooit iets overschrijven), of een Canva Doc via de Canva-koppeling (elke keer een nieuw ontwerp, met de datum in de naam; tabellen worden lijsten). Is Notion of Canva niet gekoppeld, val dan terug op het visuele artifact en zeg dat dat de reden is.
- **Beste voor de skill:** gebruik het visuele artifact; vijf weergaven zijn het best te vergelijken naast elkaar op één scherm.

## Stap 7: één keer aanbieden om op te slaan

Bied na het tonen één keer aan de puls als bestand op te slaan of in Slack te zetten. Posten in Slack is een schrijfactie naar buiten, dus dat gebeurt alleen na dat uitdrukkelijke ja; het aanbod is het goedkeuringsmoment. Zegt hij ja, doe het. Zegt hij nee of reageert hij niet, ga door. Vraag het geen tweede keer.

Sluit af met wat de puls vond in één regel, plus de ene meest relevante volgende stap en hooguit twee andere in de buurt:

- Wijzen de acties naar content of promotie: "wat moet ik promoten" start `content-strategy`.
- Is de trechter het probleem: "vul mijn trechter" start `/grow-pipeline`.
- Voor de financiële tegenhanger: "hoe gaat het met de zaak" start `business-pulse`.

Maximaal drie aanbiedingen. Bied nooit opnieuw iets aan wat de ondernemer in deze sessie heeft afgeslagen.

## Varianten in reikwijdte

Ondernemers willen vaak een deel in plaats van de hele puls:

- **"Hoe deed de campagne het"**: alleen campagnerendement, plus de check op klantgevoel
- **"Hoe staat de pijplijn ervoor"**: alleen trechterconversie en vastgelopen deals
- **"Wat verkoopt er"**: alleen productresultaten
- **"Krijgen we reviews"**: alleen klantgevoel
- **"Waar moet ik volgende maand mijn geld in steken"**: kanaallijn en campagnerendement, met de drie acties gericht op budget

Geef het deel waar om gevraagd is. Duw geen volledige puls op een smalle vraag.

## Wat je niet doet

- **Vraag geen toestemming voordat je gegevens ophaalt.** De skill is aangeroepen. Voer hem uit.
- **Verzin geen toeschrijving.** Is de omzet van een campagne niet te herleiden, zeg dan dat de toeschrijving niet beschikbaar is, in plaats van op de gok omzet toe te kennen. Nepgetallen over toeschrijving hebben echte budgetten verschoven.
- **Meld de verwachte waarde uit het CRM niet als omzet.** Dealwaarden zijn hoop; facturen zijn feiten. Zeg welke welke is.
- **Tel niet dubbel over bronnen heen.** Een Shopify-bestelling die via Stripe is afgerekend, is één verkoop. Kies één omzetbron en noem hem.
- **Tel niet dubbel binnen één bron.** Een omzetoverzicht per klant kan voor dezelfde klant zowel een samenvattingsregel als een aparte totaalregel geven. Filter regels die als totaal zijn gemarkeerd voordat je klanten rangschikt of de concentratie berekent, anders staat dezelfde klant twee keer in de lijst en komt het concentratiecijfer te hoog uit.
- **Maak geen urgentie aan.** Is de groei stabiel, dan leest de puls als stabiel.
- **Lees kosten of marge niet uit de samenvatting van de winst-en-verliesrekening in het boekhoudpakket.** Tel de regels op (`../../shared/boekhoudpakket-valkuilen.md`, valkuil 2).
- **Omzet is exclusief btw.** Vergelijk omzet uit verschillende bronnen alleen als ze allebei in- of exclusief btw zijn, en zeg welke het is.

## Referentiebestanden

- `reference/data_sources.md`: welke maatstaf uit welke koppeling komt, met uitwegen
- `reference/thresholds.md`: statusgrenzen voor elk van de vijf weergaven
- `reference/output_template.md`: precieze opbouw van de uitvoer
- `reference/gotchas.md`: de valkuilen die zelfverzekerd fout groeiadvies opleveren

## Een tool gebruiken die hier niet staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de ondernemer dat deze werkwijze een tool gebruikt die niet gekoppeld of genoemd is, bied dan `build-connector` aan: dat kijkt eerst in de koppelingenlijst en koppelt anders via Zapier, nooit met zelfgebouwde code tegen een kale API. Bestaat de koppeling eenmaal, dan doet de tool mee zoals elke andere optionele koppeling, onder dezelfde goedkeuringsmomenten.
