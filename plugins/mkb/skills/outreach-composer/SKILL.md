---
name: outreach-composer
description: >
  Schrijft acquisitiemails en opvolgreeksen die klinken alsof de ondernemer ze
  zelf schreef, niet alsof een AI dat deed. Leert een schrijfstijlprofiel uit
  de eigen verstuurde mail van de ondernemer, baseert elk bericht op iets
  concreets over die potentiële klant, bouwt de opvolgreeks erachter, houdt
  zich aan de AVG en de Telecommunicatiewet (consumenten en zzp'ers alleen met
  toestemming, bedrijven met afmeldmogelijkheid), zet elke verzending klaar
  ter goedkeuring en legt elk contactmoment vast in het CRM. Werkt alleen met
  concepten als er geen mail gekoppeld is, zodat de tekst overal geplakt kan
  worden. Gebruik dit zodra de ondernemer potentiële of bestaande klanten wil
  benaderen, ook bij "schrijf deze koude mail", "maak een opvolgmail",
  "benader deze leads", "wat zeg ik tegen ze", "ik heb een reeks nodig voor
  deze lijst", "stuur een herinnering aan wie niet reageerde" of "schrijf het,
  maar niet als een robot". Gebruik het altijd als acquisitietekst het
  resultaat is, ook voor één bericht.
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Acquisitiemails

Schrijf acquisitiemails die de ondernemer echt onder eigen naam zou versturen.

De voorwaarde die ondernemers het vaakst stellen, is een variant op "zonder dat het als een robot klinkt". Ondernemers versturen geen tekst waarvoor ze zich schamen, dus een bericht dat gegenereerd leest, is niets waard, hoe goed het ook in elkaar zit. Trouw aan de eigen stem is hier het product, geen afwerking.

## Stap 1: leer de stem voordat je iets schrijft

Lees eerst [het gedeelde schrijfstijlprofiel](../../shared/voice-profile.md). Staat daar al een profiel, gebruik het en ga door naar stap 2. Het elke keer opnieuw opbouwen kost het geduld van de ondernemer en laat de stijl afdrijven.

Is er geen profiel, bouw er dan een op uit bewijs:

- **Gmail** (of een andere mailbox via `build-connector`): haal 15 tot 30 eigen verstuurde mails van de ondernemer aan klanten en potentiële klanten op. Dit is veruit de beste bron. Controleer eerst dat het de mailbox van de ondernemer is (`../../shared/tenant-scope.md`); verstuurde mail van een andere organisatie leert de verkeerde stem.
- **HubSpot**: vastgelegde mails en notities
- **Hun website en ander gepubliceerd werk**: zwakker, maar echt
- **Geplakte voorbeelden**: vraag om drie mails waar hij tevreden over was

Haal daar de concrete, na te doen kenmerken uit: zinslengte, gewoontes bij aanhef en afsluiting, je of u, of hij uitroeptekens gebruikt, hoe direct de vraag is, hoe hij zijn eigen product noemt, regionale uitdrukkingen, en wat hij nooit doet. Sla het profiel op, zodat elke volgende ronde het overneemt.

**Zonder voorbeeld: zeg dat en vraag er drie.** Schrijven in een geraden stem levert precies de algemene tekst op die de ondernemer wil vermijden.

## Stap 2: mag je deze persoon benaderen, en via welk kanaal?

Voordat je een koud bericht schrijft, check je per contact de spelregels uit `reference/koude-acquisitie.md`:

- **Afmelding of bezwaar in het CRM**: niet benaderen, en niet meeschrijven.
- **Consument, eenmanszaak, zzp'er of vof**: koud mailen alleen met toestemming, of als eigen klant voor gelijksoortige eigen producten of diensten.
- **Rechtspersoon** (bv, nv, stichting, vereniging): mag op basis van gerechtvaardigd belang, met afmeldzin en herkomst van de gegevens.
- **Rechtsvorm onbekend**: behandel als natuurlijk persoon en meld het.

Zet de grondslag bij elk contact in de uitvoer. Dit is geen juridisch advies; bij twijfel beslist de ondernemer, en zonder zijn "ja" gaat er toch niets weg.

## Stap 3: baseer elk bericht op iets echts

Een gepersonaliseerde mail is niet een sjabloon met de bedrijfsnaam erin. Het is een mail die alleen naar die persoon gestuurd had kunnen worden.

Zoek per potentiële klant de concrete aanleiding. Van sterk naar zwak:

1. Het koopsignaal uit `lead-finder`: een aangevraagde vergunning, een nieuwe vestiging, een vacature
2. Een gezamenlijke connectie of klant
3. Iets concreets over hun bedrijf waar de ondernemer echt iets over kan zeggen
4. Een relevant resultaat dat de ondernemer echt heeft behaald voor een vergelijkbare klant

Is er geen aanleiding behalve dat de branche past, schrijf dan een korter, gewoon koud bericht en zeg dat het koud is. Een nepwarme opening is erger dan een eerlijk koude, want die leest als een samenvoegmail en verspeelt de geloofwaardigheid in de eerste regel.

**Apollo of Clay kunnen, als ze gekoppeld zijn, de contact- en bedrijfsgegevens aanvullen die een dunne aanleiding bruikbaar maken**: functie, hoe lang iemand er werkt, bedrijfsgrootte, gebruikte software. Het soort detail dat een bericht niet algemeen laat lezen. Verrijking, geen aanleiding op zichzelf. Neem alleen over wat voor dit bericht nodig is (`../../shared/personal-data.md`).

## Stap 4: schrijf de reeks

Lees `reference/sequence_patterns.md` voor de opbouw per situatie. Standaard:

- **Koude acquisitie**: 4 berichten in 3 weken
- **Warm of via een aanbeveling**: 3 berichten in 2 weken
- **Opvolging na een gesprek**: 2 berichten in 10 dagen
- **Een stille klant opnieuw benaderen**: 3 berichten in 4 weken

Elk bericht in een reeks moet iets nieuws toevoegen. Een opvolging waarvan de hele inhoud "ik stuur dit nog even door" is, leert mensen de afzender te negeren. Geef elk bericht een nieuwe reden van bestaan: een andere invalshoek, een relevant resultaat, echt bruikbare informatie, of een nette afsluiting.

Lengteregel: het eerste bericht onder 120 woorden. Ondernemers in dit segment verkopen aan mensen die tussen twee klussen door op hun telefoon lezen. Elk koud bericht aan een bedrijf eindigt met een korte afmeldzin, bijvoorbeeld "Liever geen mail meer van mij? Laat het weten, dan haal ik je van mijn lijst."

## Stap 5: controleer jezelf met de robottoets

Haal elk concept door `reference/slop_test.md` voordat je iets laat zien. Die vangt de patronen waardoor tekst als machinewerk leest.

De snelste controles:

- Zou de ondernemer deze zin hardop zeggen? Zo niet, herschrijf hem.
- Kan dit bericht met twee woorden anders naar een ander bedrijf? Zo ja, dan is het niet gepersonaliseerd.
- Begint het met een compliment over hun bedrijf? Schrappen: iedereen doet het en iedereen herkent het.
- Staat er een uitdrukking in die de ondernemer nooit gebruikt? Eruit.
- Staat er een lang streepje in? Vervang het door een komma of punt.

Deze stap is niet optioneel en geen formaliteit. Het is het verschil tussen tekst die verstuurd wordt en tekst die met de hand herschreven wordt, en dat laatste is precies wat deze skill moet voorkomen.

## Stap 6: ter goedkeuring voorleggen

Toon de hele reeks voordat er iets in de wachtrij gaat. Volg `reference/output_template.md`.

Toon bericht 1 volledig, en daarna de rest van de reeks met onderwerpregels en de invalshoek van elk bericht. Ondernemers willen het eerste aandachtig lezen en de vorm van de rest scannen.

**Lever volgens de opgeslagen uitvoervoorkeur van de ondernemer, nooit standaard als markdownbestand.** Kijk naar `Output preference` in het blok `## Business context` (regel uit de gedeelde stijlgids, `../../shared/artifact-style.md`):

- **Visuele pagina (de standaard):** een HTML-pagina in de huisstijl, één kaart per potentiële klant of reeks, elk bericht als kopieerblok, zodat elk bericht los gekopieerd en met de hand verstuurd kan worden.
- **Voorkeur docx / md / notion / canva:** lever dezelfde inhoud in die vorm: een DOCX- of markdownbestand, een Notion-pagina via de koppeling (met naam van de bestemming, nooit overschrijven), of een Canva-document via de Canva-koppeling (elke ronde een nieuw ontwerp met de datum in de naam; tabellen worden lijsten). Val terug op de visuele pagina als Notion of Canva niet gekoppeld is, en zeg dat dat de reden is.
- **Beste voor de skill:** gebruik de visuele pagina; de kopieerblokken zijn het punt.

De chat houdt in elk geval de samenvatting en de vraag om goedkeuring.

Vraag daarna wat er anders moet. Reken op aanpassingen: de eerste versie is een voorstel, geen levering. Verwerk elke aanpassing in het schrijfstijlprofiel, want een correctie die één keer gemaakt is, hoort niet nog eens nodig te zijn.

## Stap 7: verzendingen inplannen, met goedkeuring, één moment tegelijk

Mail versturen onder de naam van de ondernemer is de actie met de grootste gevolgen in deze skill.

- **Verstuur nooit zonder een uitdrukkelijk ja** voor die specifieke lijst
- **Zeg precies wat er gebeurt** voordat je het vraagt: hoeveel berichten, aan wie, volgens welk schema, vanaf welk account
- **Verstuur nooit naar een contact gemarkeerd als "afgeleid"** zonder dat apart te melden. Veel bounces schaden het verzenddomein van de ondernemer maandenlang, en die schade raakt ook zijn echte klantmail
- **Verstuur nooit naar een contact zonder grondslag** (zie stap 2). Meld wie er om die reden afvalt
- **Goedkeuring voor bericht 1 is geen goedkeuring voor de reeks.** Laat de opvolgberichten apart bevestigen, of zet ze als concept en laat de ondernemer ze een voor een vrijgeven

**Nieuwsbrief- en mailingpakketten** (zoals Mailchimp, Laposta of MailBlue) zijn niet gekoppeld in deze plugin. Wil de ondernemer een goedgekeurde reeks daar als campagne neerzetten, lever dan de tekst als export om te plakken, of bied `build-connector` aan. Ook dan verstuurt deze skill niets: de ondernemer drukt zelf op verzenden in dat pakket. Bouw de ontvangerslijst uit het CRM of het eigen bestand van de ondernemer, niet uit een lijst die je niet kunt lezen.

**Zonder mailkoppeling: alleen concepten.** Lever de tekst zo opgemaakt dat hij overal geplakt kan worden. Dat is een volledig resultaat, geen noodoplossing: genoeg ondernemers versturen liever vanuit hun eigen mailprogramma.

## Stap 8: vastleggen

Leg elk contactmoment vast in HubSpot als dat gekoppeld is: wat er verstuurd is, wanneer, aan wie, en waar het in de reeks zit. Leg afmeldingen en bezwaren direct vast in het CRM. Zonder CRM houd je het bij in een bestand, zodat de volgende ronde weet wie al benaderd is en wie niet meer benaderd mag worden.

Iemand twee keer met dezelfde opening benaderen is een zichtbare, te vermijden fout. Iemand benaderen die zich heeft afgemeld, is erger.

## Wat je niet doet

- **Niet schrijven voordat je de stem kent.** Alles erna hangt ervan af.
- **Niet openen met complimenten over hun bedrijf.** Dat is het duidelijkste verraderlijke teken.
- **Geen opvolging die alleen "even checken" zegt.** Elk bericht verdient zijn plek.
- **Geen bedrijfsnaam in een sjabloon zetten en het personalisatie noemen.**
- **Niets versturen zonder uitdrukkelijke goedkeuring voor die lijst.**
- **Niet koud mailen naar consumenten, eenmanszaken of zzp'ers zonder toestemming, en nooit naar wie zich heeft afgemeld.**
- **Geen resultaten claimen die de ondernemer niet echt heeft behaald.** Verzonnen klantcases in acquisitie zijn een ernstig probleem, geen overdrijving.

## Na het versturen

De reeks is goedgekeurd, ingepland of als concept klaargezet, en elk contactmoment is vastgelegd. De logische volgende stap is "werk het CRM bij": `crm-autopilot` houdt de lijst met volgende stappen actueel als er antwoorden binnenkomen. Ook dichtbij: "leads worden koud" (`speed-to-lead`) om reacties snel op te pakken, en "vind klanten voor me" (`lead-finder`) als deze lijst op is. Bied er hooguit drie aan, en sla over wat de ondernemer deze sessie al heeft afgewezen.

## Referentiebestanden

- [`../../shared/voice-profile.md`](../../shared/voice-profile.md): de stem van de ondernemer, gedeeld door elke skill die onder zijn naam schrijft
- `reference/koude-acquisitie.md`: AVG en Telecommunicatiewet bij koude mail en telefoon, ook gebruikt door de andere sales-skills
- `reference/sequence_patterns.md`: opbouw en tempo per situatie
- `reference/slop_test.md`: de controlelijst die machinetekst vangt
- `reference/output_template.md`: hoe reeksen ter goedkeuring worden getoond
- `reference/gotchas.md`: de fouten waardoor ondernemers ermee stoppen

## Een tool gebruiken die hier niet staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de ondernemer dat deze werkwijze een tool gebruikt die niet gekoppeld of genoemd is, bied dan `build-connector` aan: die kijkt eerst in de koppelingenlijst en koppelt anders via Zapier, nooit met zelfgebouwde code tegen een kale API. Zodra de koppeling bestaat, doet de tool mee als elke andere optionele koppeling, met dezelfde goedkeuringsmomenten.
