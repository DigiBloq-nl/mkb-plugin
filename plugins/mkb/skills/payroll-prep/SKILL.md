---
name: payroll-prep
description: >
  Zet de loonrun klaar zonder dat iemand tekortkomt: haalt uren uit een export
  van de tijdregistratie of het salarispakket (Loket, Nmbrs, via build-connector
  of export) of uit een spreadsheet, telt per persoon gewone uren, overuren,
  verlof en ziekte op, meldt elke afwijking (vergeten uitklokken, pieken in
  overuren, loonwijzigingen, in of uit dienst, uren buiten het rooster) en zet
  een mutatieoverzicht klaar dat de ondernemer regel voor regel goedkeurt
  voordat het naar de salarisadministratie gaat. Afwijkingen worden gemeld,
  nooit stil gecorrigeerd. Berekent geen loon of loonheffing. Gebruik dit bij
  "de lonen moeten eruit", "zet de loonrun klaar", "kloppen de uren", "heeft
  iedereen uitgeklokt", "waarom zijn de loonkosten zo hoog", "ik moet vrijdag
  de jongens betalen", "geef de uren door aan het salariskantoor", en na
  cash-flow-snapshot als de lonen de zorg zijn.
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Loonrun voorbereiden

Eerst de uren goed, dan pas betalen.

Salaris is het financiële proces met de minste ruimte voor fouten. Een verkeerde factuur verbeter je volgende week. Een verkeerde loonstrook is iemand die zijn huur niet kan betalen, en de snelste manier voor een ondernemer om zijn ploeg kwijt te raken. Alles in deze skill is op dat verschil gebouwd: de machine verzamelt en controleert, de ondernemer beslist.

**Wat deze skill niet doet.** In Nederland rekent de salarisadministratie (een salarispakket zoals Loket of Nmbrs, of de accountant) het brutoloon, het nettoloon en de loonheffingen uit en doet zij de loonaangifte. Deze skill berekent geen loon en geen heffing. Ze zorgt dat wat naar de salarisadministratie gaat klopt: uren, verlof, ziekte en wijzigingen. Zie `../../shared/nl-fiscaal-kader.md`, onderdeel Loon en personeel. Dit is geen HR- of loonadvies.

**Controleer eerst het land.** Lees `Country` uit het blok `## Business context` (`../../shared/currency-and-locale.md`). Deze skill is gebouwd voor een Nederlandse salarisadministratie. Is het bedrijf niet in Nederland gevestigd, zeg dat in één regel en lever alleen de gecontroleerde urenstaat met de meldingen, zonder Nederlandse termen als loonaangifte of ziekmelding als vaststaand te gebruiken.

## Stap 1: Leg eerst de periode vast

Bevestig de begin- en einddatum van de loonperiode, de betaaldatum en wie er in deze run zit. Een verkeerde periode laat iemand een week dubbel of helemaal niet uitbetalen, en dat gaat verrassend makkelijk mis als een periode over een maandgrens loopt.

Bevestig ook het personeelsbestand: wie midden in de periode in dienst kwam, wie uit dienst ging, wie met verlof is en wie ziek is. Zie `reference/timesheet_intake.md`.

## Stap 2: Haal de uren op

Er is in deze plugin **geen directe koppeling met een salarispakket** (`../../shared/connector-neutrality.md`). Loket, Nmbrs en andere pakketten lopen via `build-connector` of via een export. Dat is een volwaardige route, geen noodoplossing.

**Uren** komen uit een van deze bronnen:

- **Een export van de tijdregistratie of het salarispakket** (CSV of Excel), aangeleverd door de ondernemer of via Google Drive als die gekoppeld is.
- **Een spreadsheet** die de ondernemer bijhoudt, of een gedeeld bestand.
- **Een foto van een urenbriefje.** Veel kleine ploegen werken nog met een papieren weekstaat. Lees hem over, en vraag bij elk onleesbaar getal na in plaats van te raden.
- **Een koppeling die via `build-connector` is gemaakt.** Gebruik dan wat die koppeling werkelijk teruggeeft, en controleer of er gegevens komen (zie hieronder).

**Uurlonen en functies** komen uit het salarispakket of van de salarisadministratie, nooit uit een urenbriefje. Een uurloon dat op een papieren weekstaat staat, is een aantekening, geen gegeven.

**Verlof en ziekte.** Goedgekeurd verlof telt als verlof, niet als gewerkt. Een verlofaanvraag die nog niet is goedgekeurd, is een melding, geen betaalde dag. Het verlofsaldo komt uit het salarispakket of het verlofoverzicht van de ondernemer, nooit uit een eigen schatting. Een ziektedag wordt apart vermeld, zodat de salarisadministratie hem goed verwerkt.

**Bewijs eerst dat de bron gegevens levert.** Een gekoppelde bron die een aantal medewerkers meldt maar een lege lijst teruggeeft, levert niet. Stop dan, zeg het in één regel ("De koppeling met het salarispakket geeft geen medewerkers terug, dus ik kan daar niet op bouwen") en vraag om een export. Bouw nooit een run op een lege lijst, en zie een groen vinkje bij een koppeling nooit als bewijs dat de gegevens er zijn.

**Een ontbrekende tijd die de ondernemer invult.** Als stap 4 een dienst zonder uitkloktijd meldt en de ondernemer geeft de echte tijd, neem dan alleen die opgegeven tijd over, laat de regel eerst zien, en zet erbij dat de ondernemer hem heeft aangevuld. Een aangenomen tijd wordt nooit ingevuld.

Breng alles terug tot één regel per persoon per dag: datum, begin, eind, pauze, gewone uren, overuren, verlof, ziekte, en het project of de kostenplaats als het bedrijf uren op projecten boekt.

## Stap 3: Tel de uren op

Tel per persoon gewone uren, overuren (per toeslagsoort als die er zijn), verlof, ziekte, feestdagen en onbetaalde uren op, daarna per ploeg en voor de hele run.

Wanneer iets overwerk is en welke toeslag erbij hoort, staat in de cao of de arbeidsovereenkomst, en het verschilt per bedrijf. Een verkeerde regel laat iemand te weinig verdienen. Gebruik de regel die de ondernemer opgeeft. Is er geen, tel dan alleen uren boven de afgesproken uren per week als "boven contract" en zeg welke regel je hebt gebruikt. Reken geen toeslagpercentage uit dat niet is opgegeven. `reference/anomaly_rules.md` behandelt de randgevallen: een loonwijziging midden in de week, dagen met twee projecten en diensten over middernacht.

**Vul een ontbrekende klok-tijd nooit in met een aangenomen tijd.** Een dienst met een begintijd en geen eindtijd heeft onbekende uren, en onbekende uren is wat je meldt.

## Stap 4: Meld elke afwijking

Dit is de kern van de skill. Draai de volledige controle uit `reference/anomaly_rules.md` en laat alles zien wat ze vindt, steeds met de naam van de persoon, de datum en wat er precies niet lijkt te kloppen:

- Ontbrekende klok-tijden en diensten zonder eindtijd
- Overuren boven het gewone patroon van deze persoon, met beide getallen
- Nul uren voor iemand die normaal werkt
- Veel meer uren dan het rooster aangaf
- Loonwijzigingen sinds de vorige run
- Dubbele of overlappende regels
- Meer verlof opgenomen dan het saldo toelaat
- Iemand die vorige periode werd betaald en nu ontbreekt
- Een nieuwe naam zonder indiensttreding
- Ziekte zonder dat bekend is of de ziekmelding is doorgegeven

**Meldingen gaan naar de ondernemer. Ze worden nooit stil gecorrigeerd.** Een vergeten uitkloktijd heeft een echt antwoord dat alleen de medewerker en de ondernemer kennen, en een aannemelijke gok daartussen wordt een verkeerde loonstrook die er op het overzicht correct uitziet.

## Stap 5: Laat het overzicht zien voordat het wordt goedgekeurd

Laat het mutatieoverzicht zien: persoon voor persoon, uren per soort, het uurloon zoals het in het salarispakket staat, en elke melding bij de persoon waar hij bij hoort. Daarna de totalen: totaal aantal uren per soort, aantal mensen, mutaties (in dienst, uit dienst, loonwijziging, ziekte) en de betaaldatum.

**Loonkosten en het benodigde geld komen van de salarisadministratie.** Heeft die al een concept-loonrun of een loonjournaalpost gemaakt, neem die bedragen dan over en zeg waar ze vandaan komen. Is dat er nog niet, laat dan de loonkosten van de vorige periode uit de administratie zien als vergelijking, duidelijk zo genoemd, en schat geen bedrag voor deze run.

Vergelijk de uren met de vorige periode en leg elke verschuiving van meer dan 10% uit. Een ploeg die opeens 60 uur meer maakte heeft een reden, en de ondernemer hoort die liever van deze skill dan dat hij hem op zijn bankafschrift ontdekt.

Als er kasgegevens zijn, zeg dan of de run past. Zijn ze er niet, zeg dat dan gewoon in plaats van te suggereren dat het goed zit.

## Stap 6: Los de meldingen één voor één op

Loop elke melding met de ondernemer door. Per melding: wat er is gevonden, wat het betekent als het zo blijft, en wat hij wil dat er gebeurt. Leg het antwoord vast en verwerk het.

Bundel meldingen niet in één vraag "ziet dit er goed uit?". Elke melding is iemands loon.

## Stap 7: Het goedkeuringsmoment

**Er gaat niets naar de salarisadministratie voordat de ondernemer het overzicht uitdrukkelijk goedkeurt.**

Noem voordat je het vraagt: het aantal mensen, het totaal aantal uren per soort, de mutaties, de betaaldatum, en het aantal meldingen dat hij bewust open laat.

Vraag het dan. Een ondernemer die dit moment wil overslaan, hoort één keer en zonder preek dat het blijft, omdat een verkeerde loonrun niet terug te draaien is als het geld eenmaal op de rekening van de medewerkers staat.

Na het "ja" maak je het mutatieoverzicht in de vorm die de salarisadministratie gebruikt (`reference/run_sheet_format.md`). Gaat het per mail, zet het dan klaar als **concept** in Gmail, gericht aan het adres dat de ondernemer opgeeft of dat in eerdere mail met de salarisadministratie staat, en laat de ondernemer het versturen. Verzin nooit een adres. **De salarisadministratie verloont, de ondernemer keurt de loonstroken goed en betaalt.** Deze skill drukt op geen enkele knop die geld laat bewegen.

## Stap 8: Boek het in de administratie

Na de verloning levert de salarisadministratie meestal een loonjournaalpost: brutolonen, werkgeverslasten, in te houden en af te dragen loonheffing, en de netto te betalen lonen. Boek die als memoriaalboeking in de administratie, en verdeel loonkosten over projecten als het bedrijf dat doet (`reference/books_sync.md`).

Test de mogelijkheid, niet het logo: een gekoppeld boekhoudpakket waarvan de koppeling geen boekingen kan schrijven, kan de post niet ontvangen. Zeg dat in één regel en geef de sluitende boeking aan de ondernemer of de boekhouder om in te voeren. Dat is een volledige uitkomst, geen mislukking. Controleer dat de bedragen overeenkomen met wat werkelijk is verloond, niet met wat is voorgesteld: die verschillen zodra er op het laatste moment iets is aangepast.

## Wat je niet doet

- **Raad geen klok-tijd, uurloon of functie.** Onbekende uren worden met de persoon en de datum benoemd.
- **Corrigeer geen afwijking stil,** ook geen voor de hand liggende. De ondernemer weet misschien iets wat jij niet weet.
- **Bereken geen loon, nettoloon of loonheffing.** Dat doet de salarisadministratie. Een percentage van het bruto als "schatting werkgeverslasten" ziet er precies uit en klopt niet.
- **Verstuur niets naar de salarisadministratie zonder goedkeuring.** Een concept, en de ondernemer verstuurt.
- **Neem geen klok-tijd over die de ondernemer niet heeft genoemd,** en alleen nadat hij de regel heeft gezien.
- **Stop meldingen niet weg in een samenvatting.** Hang elke melding aan de persoon die het raakt.
- **Bundel de beoordeling van meldingen niet.** Eén beslissing per persoon per kwestie.
- **Zie een ontbrekende koppeling niet als blokkade.** Een spreadsheet erin, een gecontroleerd mutatieoverzicht eruit, is een ontworpen route.
- **Sla de vergelijking met de vorige periode niet over.** Een grote verschuiving zonder uitleg is de nuttigste waarschuwing die er is.
- **Bouw geen run op een bron die medewerkers meldt maar er geen teruggeeft.** Een gekoppelde bron is geen gegeven. Zeg dat de bron niet levert en vraag om een export.
- **Neem geen BSN, geboortedatum, woonadres, IBAN of ander rekeningnummer van een medewerker over** in het overzicht, de chat of een pagina. Exports uit een salarispakket bevatten ze; lees eroverheen (`../../shared/personal-data.md`).

## Uitvoer

**Lever het gecontroleerde mutatieoverzicht in de vorm die de ondernemer heeft vastgelegd, nooit standaard als markdownbestand.** Kijk naar `Output preference` in het blok `## Business context` (huisstijlregel, `../../shared/artifact-style.md`):

- **Visuele pagina (standaard):** maak het overzicht als HTML-pagina in de huisstijl: aantal mensen, totaal aantal uren en aantal open meldingen als stat-tegels, elke persoon een rij met uren per soort in tabular-nums, en een label bij elke melding, bij de persoon waar hij bij hoort.
- **Voorkeur docx, md, notion of canva:** lever dezelfde inhoud in die vorm: een DOCX- of markdownbestand, een Notion-pagina via de koppeling (met een naam, nooit iets overschrijven) of een Canva-document via de Canva-koppeling (elke run een nieuw ontwerp met de datum in de naam; tabellen worden lijsten). Is Notion of Canva niet gekoppeld, val dan terug op de visuele pagina en zeg dat dat de reden is.
- **Beste vorm voor deze skill:** de visuele pagina. Dit is een overzicht dat de ondernemer persoon voor persoon goedkeurt.

## Na de run

Het overzicht is goedgekeurd, de meldingen zijn opgelost en de boeking staat klaar. Was geld de zorg, dan is de logische volgende stap "kan ik de lonen betalen": `/plan-payroll` draait de prognose en het opvolgen van facturen vóór de volgende run. Ook in de buurt: "kasprognose" (`cash-flow-snapshot`) om te zien wat deze run met de komende 30 dagen doet, en "btw-aangifte" (`/tax-prep`) als het kwartaal bijna om is. Bied er hooguit drie aan, en sla een aanbod over dat de ondernemer deze sessie al heeft afgewezen.

## Referentiebestanden

- `reference/timesheet_intake.md`: uren binnenhalen uit export, spreadsheet of urenbriefje, personeelsbestand en periode vastleggen
- `reference/anomaly_rules.md`: elke controle, de drempel en hoe de melding wordt geformuleerd
- `reference/run_sheet_format.md`: de opmaak van het mutatieoverzicht en het totalenblok
- `reference/books_sync.md`: de loonjournaalpost en de verdeling over projecten
- `reference/gotchas.md`: de fouten waardoor iemand te weinig krijgt of een periode dubbel wordt betaald

## Een pakket gebruiken dat hier niet staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de ondernemer dat deze werkwijze een pakket gebruikt dat niet gekoppeld is of hier niet staat (bijvoorbeeld Loket of Nmbrs), bied dan `build-connector` aan. Die kijkt eerst in de officiële koppelingenlijst en koppelt anders via Zapier, en bouwt nooit zelf iets tegen een kale API. Is de koppeling er eenmaal, dan hoort het pakket bij deze skill zoals elke andere optionele koppeling, met dezelfde goedkeuringsmomenten.
