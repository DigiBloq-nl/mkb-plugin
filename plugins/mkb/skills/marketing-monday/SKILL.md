---
name: marketing-monday
description: Levert de wekelijkse groeibriefing als één samengevoegd stuk. Of de groeimotor werkt, wat klanten openbaar en privé zeggen, wat concurrenten echt veranderden, en de drie groeiacties die deze week de moeite waard zijn. De groeitegenhanger van de maandagbriefing, die growth-pulse en review-reputation aan elkaar koppelt en er een concurrentiescan via het web aan toevoegt, samengevoegd tot één pagina in plaats van drie rapporten. Biedt één keer aan om wekelijks te draaien en zet dat bij een ja op. Gebruik dit zodra de ondernemer een terugkerende of eenmalige groeicheck wil, met zinnen als "hoe gaat het met de marketing", "groeicheck voor deze week", "geef me mijn maandagbriefing over groei", "wat moet ik deze week aan groei doen", "winnen of verliezen we terrein" of "zet een wekelijkse marketingupdate op". Gebruik het als de ondernemer vraagt hoe het bedrijf groeit in plaats van hoe het zijn rekeningen betaalt.
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

Draai de wekelijkse groeibriefing door twee skills aan elkaar te koppelen (`growth-pulse` voor de vraag of de motor werkt en `review-reputation` voor wat klanten zeggen) en daar een concurrentiescan via het web aan toe te voegen. De drie delen voeden één samengevoegde briefing; dit zijn geen drie aan elkaar geniete rapporten.

Koppelingen: één van PayPal, Shopify of HubSpot is genoeg om te draaien. Apollo, Clay en Stripe voegen elk een laag toe, net als een boekhoudpakket (Digibloq, Moneybird, Xero, Zoho Books; Exact Online via `build-connector`, e-Boekhouden via export). Advertentieplatforms (Meta, Google Ads, TikTok) leveren via een Zapier-koppeling uit `build-connector` of via een CSV-export de betaalde laag aan stap 1 via growth-pulse: de uitgaven, resultaten en kosten per resultaat van vorige week naast de omzetlijn, gemeld als de eigen claim van het platform naast het aantal leads in het CRM, nooit vermengd (`../growth-pulse/reference/data_sources.md`). Een nieuwsbriefprogramma (Mailchimp, Laposta en dergelijke; via `build-connector` of een export) levert het mailkanaal aan stap 1: campagneresultaten met omzettoeschrijving en de groei van het adressenbestand. Het is in deze briefing alleen lezen: hier wordt niets geschreven of verstuurd, en de toegeschreven omzet wordt gemeld als de eigen claim van het mailkanaal naast de cijfers van platform en CRM, nooit tot één getal vermengd. Zonder enige koppeling gaan CSV-exports en geplakte reviews erin, en de concurrentiescan draait via het web zonder koppeling.

Standaardperiode: de laatste 7 dagen voor de puls, de laatste 90 dagen voor reviews, en sinds de vorige run voor de volglijst van concurrenten.

## Stap 1: werkt de motor (growth-pulse)

Start de werkwijze van de skill `growth-pulse`. Haal alle koppelingen in één parallelle ronde op; na elkaar ophalen is een wachttijd waar niemand twee keer op wacht.

**In:** wat er gekoppeld is, of exports. **Uit:** kanaallijn, trechterconversie, campagnerendement, productresultaten en klantgevoel, elk met een status, en alles wat ontbreekt als "n.v.t." in plaats van stilletjes weggelaten.

**Overdracht:** neem de ene zin mee die de periode verklaart, plus de grootste uitval in de trechter en elk product dat de hele lijn draagt. Neem niet het volledige overzicht met vijf weergaven mee in de samengevoegde briefing.

**Geen goedkeuringsmoment hier.** De opdracht is gegeven; voer hem uit. Gegevens lezen vraagt geen goedkeuring.

## Stap 2: wat klanten zeggen (review-reputation)

Start de werkwijze van de skill `review-reputation`.

**In:** openbare reviews (Google, Kiyoh, Trustpilot en andere), geschillen in PayPal, tickets in HubSpot, mailwisselingen met klachttaal, en geplakte of geëxporteerde reviews als niets ze rechtstreeks leest. **Uit:** drie tot vijf thema's met letterlijke citaten, reviews die een antwoord nodig hebben, en klanten die stil zijn geworden.

**Overdracht:** neem de thema's en de richting van de score mee. Neem de geschreven antwoorden mee als aparte goedkeuringsrij, niet als inhoud van de briefing.

**Goedkeuringsmoment:** niets wordt openbaar geplaatst zonder dat de ondernemer het eerst leest, één review per keer. Dit goedkeuringsmoment blijft in de keten volledig staan: een samengevoegde briefing is geen algemene toestemming om namens de ondernemer te antwoorden.

Is de lijst met stille klanten de moeite waard, verwijs dan naar `/reactivate` in plaats van in deze briefing terugwinberichten te schrijven.

## Stap 3: wat concurrenten deden (onderzoek op het web)

Voer dit deel hier zelf uit; er is geen koppeling voor nodig. Kijk in de opgeslagen volglijst van concurrenten van de ondernemer (of vraag de eerste keer om drie of vier namen en sla ze op) en scan openbare bronnen: hun website en prijspagina's, activiteit op social en in advertenties (bijvoorbeeld de openbare advertentiebibliotheek van Meta), vacatures en eventuele berichten in de pers. Voeg aantekeningen over gewonnen en verloren deals uit HubSpot toe als HubSpot gekoppeld is.

**Uit:** wat er veranderde, met waargenomen feiten en gevolgtrekkingen apart benoemd en alles gedateerd. Presenteer een gevolgtrekking nooit als waarneming.

**Overdracht:** neem alleen wezenlijke veranderingen mee. Een rustige week wordt gemeld als een rustige week: drie regels, geen opvulling. Die eerlijkheid zorgt dat de week waarin echt iets gebeurt, aankomt.

**Goedkeuringsmoment:** niets handelt op deze informatie. Een prijswijziging of campagne is het besluit van de ondernemer.

## Stap 4: samenvoegen tot één briefing

Dit is de stap die de opdracht waardevol maakt, dus kort hem niet af.

De uitvoer is **één pagina**, niet drie onderdelen die ongewijzigd worden doorgegeven. Lees de drie invoeren samen en zoek waar ze elkaar verklaren. De verbanden die meestal tellen:

- Een dalend klantgevoel terwijl de omzet gelijk blijft, is de vroege waarschuwing die twee maanden later in de omzet zichtbaar wordt.
- Een prijswijziging van een concurrent op een product waarvan de marge al dun is, is een besluit, geen notitie.
- Een dalende winratio bij veel leads, plus klachten in reviews over de reactietijd, is één verhaal dat twee keer verteld wordt.
- Een groeiende lijst stille klanten samen met een nieuwe vestiging van een concurrent is klantverlies met een aanwijsbare oorzaak.

Opbouw:

1. **Kop**: het ene wat deze week telt, in één zin
2. **Hoe de groei presteerde**: de getallen, elk met zijn vergelijking
3. **Wat klanten zeiden**: thema's met letterlijke citaten
4. **Wat er om je heen veranderde**: zetten van concurrenten, waargenomen en gedateerd
5. **Doe deze drie dingen deze week**: precies drie, gerangschikt op de grootte van het effect

Elke actie heeft nodig: wat te doen, het getal uit deze briefing dat het rechtvaardigt, en ruwweg wat het waard is in euro's. Rangschik op effect, niet op gemak: Ray Okonkwo kan zelf beoordelen wat makkelijk is; alleen de briefing kan hem vertellen wat groot is.

Is het eerlijke antwoord dat er niets hoeft te veranderen, zeg dat dan. Een briefing die elke week drie acties verzint, leert de ondernemer ze allemaal te negeren.

## Stap 5: bied het ritme één keer aan

Bied aan dit wekelijks te draaien. Vraag het één keer. Bij een ja zet je het schema op en bevestig je dag en tijd (standaard maandagochtend, tijdzone Europe/Amsterdam). Bij nee of geen antwoord ga je door en vraag je het in dezelfde run niet opnieuw.

Elke ingeplande run vergelijkt met de vorige en schuift het ijkpunt op, want verandering betekent alleen iets ten opzichte van een ijkpunt.

## Goedkeuringsmomenten (moeten blijven staan)

- Geen openbaar antwoord op een review zonder goedkeuring per review.
- Geen terugwinbericht vanuit deze opdracht; dat is `/reactivate`.
- Geen prijs- of campagneactie op basis van informatie over concurrenten. Adviseer en stop.
- Het ritme wordt alleen ingesteld na een uitdrukkelijk ja.
- Mislukt een koppeling, noem haar dan in de bronregel en ga door. Een benoemd gat is informatie; een stil gat ziet eruit als goed nieuws.

## Wat je niet doet

- **Niet drie rapporten aan elkaar nieten.** Eén samengevoegde briefing met drie acties aan het eind is het product. Leest de uitvoer als een groeideel, dan een reviewdeel, dan een concurrentiedeel zonder verbindende zin ertussen, dan is het mislukt.
- **Een rustige week niet opvullen.** "Er veranderde niets wezenlijks" beschermt de geloofwaardigheid van de week waarin wel iets veranderde.
- **Geen toeschrijving of zet van een concurrent verzinnen.** Beide worden aan anderen doorverteld.
- **Verwachte dealwaarde uit het CRM niet als omzet melden.** Dealwaarden zijn hoop; facturen zijn feiten.
- **Niet meer dan één keer naar het schema vragen.**
- **Niet meer dan drie acties.** Vier is een takenlijst waar niemand aan werkt.
- **Kosten of marge niet uit de samenvatting van de winst-en-verliesrekening in het boekhoudpakket lezen.** Een samenvattingsveld kan nul tonen terwijl er echte regels zijn; tel de regels op (`../../shared/boekhoudpakket-valkuilen.md`, valkuil 2).

## Uitvoer

Eén pagina in de chat, met de drie acties als laatste. Bied één keer aan haar als bestand op te slaan of in Slack te zetten, en vraag daarna niet meer.

Lever de samengevoegde briefing ook in de vorm die de ondernemer heeft vastgelegd, nooit standaard als markdownbestand. Kijk naar `Output preference` in het blok `## Business context` (regel uit de gedeelde stijlgids, `../../shared/artifact-style.md`):

- **Visueel artifact (de standaard):** toon de briefing als HTML-pagina in de huisstijl. Eén pagina, die de samenvoeging volgt: groeitegels voor de kopgetallen, een paneel met thema's uit het klantgevoel met letterlijke citaten, de lijst met veranderingen bij concurrenten gedateerd en gelabeld als waargenomen of afgeleid, en als laatste een paneel met de drie acties. De samenvatting in de chat blijft; het artifact is aanvullend, nooit het enige exemplaar.
- **Voorkeur docx / md / notion / canva:** lever dezelfde inhoud in die vorm: een DOCX- of markdownbestand, een Notion-pagina via de koppeling (benoemde bestemming, nooit iets overschrijven), of een Canva Doc via de Canva-koppeling (elke keer een nieuw ontwerp, met de datum in de naam; tabellen worden lijsten). Is Notion of Canva niet gekoppeld, val dan terug op het visuele artifact en zeg dat dat de reden is.
- **Beste voor de skill:** gebruik het visuele artifact; een weekbriefing wordt gescand, niet gearchiveerd.

## Afsluitend aanbod

Eindig met één regel over wat er is geleverd: de kop van de week en de drie acties. Bied daarna de ene meest relevante volgende stap aan met de precieze zin waarmee je hem start, meestal "win stille klanten terug" (`/reactivate`) als de lijst met stille klanten de moeite waard is. Bied hooguit twee andere aan uit de tabel van de router, zoals "wat moet ik promoten?" (`content-strategy`) of "wie moet ik bellen?" (`lead-triage`). Maximaal drie aanbiedingen, en bied nooit opnieuw iets aan wat de ondernemer in deze sessie al heeft afgeslagen.

## Een tool gebruiken die hier niet staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de ondernemer dat deze werkwijze een tool gebruikt die niet gekoppeld of genoemd is, bied dan `build-connector` aan: dat kijkt eerst in de koppelingenlijst en koppelt anders via Zapier, nooit met zelfgebouwde code tegen een kale API. Bestaat de koppeling eenmaal, dan doet de tool mee zoals elke andere optionele koppeling, onder dezelfde goedkeuringsmomenten.
