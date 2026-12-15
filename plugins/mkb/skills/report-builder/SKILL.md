---
name: report-builder
description: >
  Maakt van een beschrijving in gewone woorden een echt, herhaalbaar rapport:
  legt de cijfers vast, haalt ze op uit de gekoppelde bronnen, levert een
  samenvatting in de chat plus een XLSX-werkmap, en bewaart de definitie zodat
  hetzelfde rapport op verzoek of op schema opnieuw draait. Van "omzet per
  vestiging tegenover vorig jaar" tot de ouderdomsanalyse van debiteuren of
  loonkosten als percentage van de omzet. Werkt volledig vanuit een geüploade
  CSV of XLSX als er geen koppeling is. Gebruik dit zodra de ondernemer vraagt
  om een rapport, overzicht, cijferpakket of vaste cijfers, ook bij zinnen als
  "kun je dit elke week bijhouden", "ik wil deze cijfers elke maand zien", "maak
  een rapport over", "hetzelfde rapport als vorige keer" of "zet een overzicht
  met kerncijfers in elkaar". Gebruik het ook als de ondernemer de cijfers
  noemt zonder het woord rapport.
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Rapportbouwer

De ondernemer beschrijft een rapport één keer. Jij bouwt het, draait het en bewaart de definitie, zodat het nooit meer beschreven hoeft te worden.

Ondernemers halen met de hand cijfers uit drie overzichten en proberen zelf het verhaal te vinden. Het werk is daar een eind aan maken.

## Stap 1: Kijk of er al een definitie is

Lees eerst `reference/saved_reports.md` en kijk of dit rapport al bestaat. Kijk ook of er een `report-definitions.md` in de werkmap staat: daar komen definities terecht als de skillmap niet beschrijfbaar is (zie stap 7).

Zegt de ondernemer "hetzelfde rapport als vorige keer", "draai de wekelijkse" of noemt hij een rapport waarvan je een definitie hebt, ga dan meteen naar stap 4 en draai het. Iemand opnieuw ondervragen over een rapport dat hij al heeft vastgelegd, is de snelste manier om deze skill kapot te laten voelen.

Past er niets, ga dan door.

## Stap 2: Maak van de beschrijving een specificatie

Ondernemers beschrijven rapporten losjes: "elke maandag omzet per vestiging tegenover vorig jaar, ouderdomsanalyse debiteuren en loonkostenpercentage". Die zin bevat vier aparte beslissingen. Leg ze vast in een specificatie volgens `reference/report_spec.md`:

- **Cijfers:** elk met naam, berekening en bron
- **Indeling:** per vestiging, product, klant, kanaal, verkoper
- **Vergelijking:** met de vorige periode, met vorig jaar, met een doel
- **Periode:** wat elke run beslaat
- **Ritme:** eenmalig, wekelijks, maandelijks, per kwartaal

Leid af wat redelijk af te leiden is. "Omzet per vestiging tegenover vorig jaar" geeft je het cijfer, de indeling en de vergelijking; vraag daar niet naar. Vraag alleen wat echt onduidelijk is, en vraag het in één keer in plaats van vraag voor vraag.

De twee vragen die bijna altijd de moeite waard zijn:

- Welke periode beslaat elke run: kalendermaand, de laatste 30 dagen, de maand tot nu toe?
- Wordt een cijfer als "loonkostenpercentage" gemeten tegen de omzet of tegen de totale kosten?

Hier de fout in gaan geeft een rapport dat er goed uitziet en stil fout is, en dat is erger dan vragen.

Bedragen zijn in euro en exclusief btw, tenzij de ondernemer iets anders zegt (`../../shared/currency-and-locale.md`). Zet het in de specificatie als omzet inclusief btw wordt gevraagd.

## Stap 3: Bevestig de specificatie één keer

Laat de vastgelegde specificatie in een compact blok zien. Vraag één bevestiging en bouw dan. Loop de specificatie niet veld voor veld met de ondernemer door: hij beschreef dit in één zin en verwacht één antwoord.

Verbetert hij iets, verwerk het en ga door. Laat het niet nog een keer bevestigen.

## Stap 4: Haal de gegevens op

Stuur alle bronaanroepen in één parallelle ronde uit. Zie `reference/data_sources.md` voor welk cijfer uit welke koppeling komt.

Bronnen, tegelijk geprobeerd:

- **Het boekhoudpakket:** Digibloq, Moneybird, Xero of Zoho Books, welke er gekoppeld is; ze zijn gelijkwaardig volgens `../../shared/connector-neutrality.md`. E-Boekhouden en Exact Online komen binnen via `build-connector` of een export. Winst-en-verliesrekening, omzet, kosten, ouderdomsanalyse debiteuren en crediteuren, indeling naar kostenplaats of project. Zijn er twee boekhoudpakketten gekoppeld, vraag dan welke leidend is en neem de totalen uit dat pakket
- **Het CRM:** HubSpot, Monday.com of Zoho CRM: deals, fasen, eigenaren, sluitdata, waarde van de pijplijn
- **Betalingen:** PayPal en Stripe: uitbetalingen, kosten, terugbetalingen, transactiedetail. Mollie en de bank via een export
- **Shopify:** bestellingen, omzet per artikel, verzendstatus

Geeft een bron een fout of niets terug, noteer dat en ga verder. Houd nooit het hele rapport tegen om één slechte koppeling.

**Helemaal geen koppelingen is een ondersteunde route, geen mislukking.** Vraag om een CSV- of XLSX-export, lees die en bouw hetzelfde rapport uit het bestand. Zeg het gewoon: "Ik zie geen gekoppelde bron. Exporteer het omzetoverzicht uit je pakket en zet het hier neer; dan bouw ik hetzelfde rapport daaruit." Ondernemers met veel losse pakketten werken zo, en het rapport is net zo goed.

## Stap 5: Rekenen en controleren

Reken elk cijfer uit de specificatie uit. Controleer de uitkomsten voordat je ze laat zien. Lees `reference/gotchas.md` voor de fouten die echt voorkomen, en `../../shared/boekhoudpakket-valkuilen.md` voor wat er bij boekhoudkoppelingen mis kan gaan.

De controles die echte fouten vangen:

- **Periodegrenzen.** Een halve lopende maand tegenover een volle vorige maand ziet er altijd uit als een instorting. Vergelijk gelijke periodes, of zet er duidelijk bij dat de periode nog loopt.
- **Dubbeltellingen.** Een Shopify-bestelling en de uitbetaling via Stripe zijn één verkoop. Zijn beide gekoppeld, kies dan één bron voor de omzet en zeg welke.
- **Lege groepen.** Een vestiging zonder omzet deze periode verschijnt met een nul, niet helemaal niet. Een verdwenen rij leest als een gegevensprobleem.
- **Totalen die niet aansluiten.** Tellen de gegroepeerde rijen niet op tot het totaal, zeg dat dan in plaats van een getal te publiceren dat je niet kunt verdedigen.
- **Met of zonder btw.** Een omzet uit de boekhouding (exclusief btw) en een omzet uit een betaalplatform (inclusief btw) zijn niet vergelijkbaar. Zeg welke het is.

## Stap 6: Leveren

Altijd twee stukken, in deze volgorde.

**Eerst de samenvatting in de chat.** Volg `reference/output_template.md`. Begin met wat er veranderde en wat het betekent, niet met een tabel. De ondernemer vroeg om een rapport omdat hij een beslissing wil nemen, niet om een spreadsheet.

Schrijfregels, dezelfde als voor elke rapportskill in deze plugin:

- Getallen eerst, woorden daarna. Niet "de omzet was sterk", maar "€ 43.200, 8% meer dan vorig jaar".
- Elk getal krijgt zijn vergelijking. Een getal zonder ijkpunt is een gemist inzicht.
- Noem de uitschieter. "Zwolle zit 22% lager, als enige vestiging onder vorig jaar" is beter dan "de resultaten waren wisselend".
- Hooguit drie bevindingen in de samenvatting. De werkmap bevat de rest.

**Dan de XLSX.** Eén tabblad per groep cijfers, eerst een overzichtstabblad, en de ruwe opgehaalde gegevens op een laatste tabblad zodat de ondernemer je berekening kan nalopen. Bouw de werkmap met een script, niet met de hand. Gebruik de getalnotatie `€ #.##0,00` of de landinstelling `nl-NL`.

**Dan de rapportpagina, in de vorm die de ondernemer heeft vastgelegd, nooit standaard als markdownbestand.** Kijk naar `Output preference` in het blok `## Business context` (huisstijlregel, `../../shared/artifact-style.md`):

- **Visuele pagina (standaard):** maak het rapport als HTML-pagina in de huisstijl: elk kerncijfer is een stat-tegel met zijn vergelijking als contextregel; de gegroepeerde rijen (per vestiging, product, verkoper) staan in een tabel met rechts uitgelijnde tabular-nums; een cijfer tegenover een doel krijgt een statuslabel (goed: op doel, waarschuwing: zakt weg, kritiek: gemist); de drie bevindingen openen de pagina in een eigen vak; bronnen met "n.v.t." staan in één rustige regel onderaan. Als aanvulling op de samenvatting in de chat en de werkmap, nooit in plaats ervan.
- **Voorkeur docx, md, notion of canva:** lever dezelfde inhoud in die vorm: een DOCX- of markdownbestand, een Notion-pagina via de koppeling (met een naam, nooit iets overschrijven) of een Canva-document via de Canva-koppeling (elke run een nieuw ontwerp met de datum in de naam; tabellen worden lijsten). Is Notion of Canva niet gekoppeld, val dan terug op de visuele pagina en zeg dat dat de reden is. De XLSX gaat altijd mee.
- **Beste vorm voor deze skill:** de visuele pagina. Een rapport wordt op een scherm gelezen en week op week vergeleken.

## Stap 7: Bewaar de definitie

Voeg de specificatie toe aan `reference/saved_reports.md`, met de datum waarop hij is gemaakt en het ritme. Dat maakt het rapport terugkerend in plaats van eenmalig.

Kan dat bestand niet worden beschreven (de skillmap is in de meeste geïnstalleerde omgevingen alleen-lezen), schrijf de definitie dan naar `report-definitions.md` in de werkmap van de ondernemer en zeg waar hij staat. Een definitie die stil niet is opgeslagen, is dezelfde fout als nooit opslaan.

Vroeg de ondernemer om een ritme, bevestig het dan in één regel: "Opgeslagen. Ik draai dit elke eerste maandag van de maand." Het schema hoort bij deze skill; er is geen aparte opdracht voor nodig.

## Na de run

Eén regel: het rapport is gedraaid en de definitie is opgeslagen. Dan de meest relevante volgende stap, met hooguit twee andere in de buurt:

- "Het weekpakket, op schema" draait `/report-pack` om dit met context op een vast ritme te leveren.
- "Hoe gaat het met het bedrijf?" draait `business-pulse` voor het beeld rond deze cijfers.
- "Kasprognose" draait `cash-flow-snapshot` als het rapport een vraag over geld opriep.

Hooguit drie aanbiedingen. Herhaal nooit een aanbod dat de ondernemer deze sessie heeft afgewezen.

## Wat je niet doet

- **Ondervraag de ondernemer niet over een rapport dat hij al heeft vastgelegd.** Kijk elke keer eerst in `saved_reports.md`.
- **Vraag geen toestemming om gegevens op te halen.** De skill is aangeroepen. Draai hem.
- **Verzin geen getal.** Gaf een bron niets terug, schrijf dan "n.v.t." en noem de bron. Een aannemelijk getal in een rapport dat de ondernemer doorstuurt naar zijn bank is een ernstige fout (`../../shared/absent-is-not-zero.md`).
- **Begin niet met de tabel.** De samenvatting is het product; de werkmap is de bijlage.
- **Zie "geen koppelingen" niet als blokkade.** De CSV-route is een volwaardige werkwijze.

## Referentiebestanden

- `reference/report_spec.md`: de opmaak van de specificatie, met uitgewerkte voorbeelden
- `reference/data_sources.md`: welk cijfer uit welke koppeling komt, met terugvalroutes
- `reference/output_template.md`: de precieze opbouw van de samenvatting en de werkmap
- `reference/saved_reports.md`: opgeslagen rapportdefinities, die in de loop van de tijd worden aangevuld
- `reference/gotchas.md`: de fouten die zelfverzekerd foute rapporten opleveren

## Een pakket gebruiken dat hier niet staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de ondernemer dat deze werkwijze een pakket gebruikt dat niet gekoppeld is of hier niet staat, bied dan `build-connector` aan. Die kijkt eerst in de officiële koppelingenlijst en koppelt anders via Zapier, en bouwt nooit zelf iets tegen een kale API. Is de koppeling er eenmaal, dan hoort het pakket bij deze skill zoals elke andere optionele koppeling, met dezelfde goedkeuringsmomenten.
