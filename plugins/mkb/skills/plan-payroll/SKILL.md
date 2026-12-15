---
name: plan-payroll
description: >
  Doorloopt de keten rond de lonen: kasprognose tot en met de betaaldatum met
  cash-flow-snapshot, herinneringen voor openstaande facturen met invoice-chase
  om een tekort te dichten, en het mutatieoverzicht voor de
  salarisadministratie met payroll-prep (uren, afwijkingen, mutaties). De
  salarisadministratie verloont; deze keten berekent geen loon en drukt nooit
  op de betaalknop. Bouwt op het boekhoudpakket (Digibloq, Moneybird, Xero of
  Zoho Books, of e-Boekhouden en Exact Online via build-connector of export),
  met Gmail, PayPal en Stripe voor detail, en valt terug op CSV-exports en
  urenlijsten. Gebruik dit bij "kan ik de lonen betalen", "vrijdag moeten de
  lonen eruit", "plan de lonen", "heb ik genoeg om de ploeg te betalen" of "de
  lonen moeten eruit maar het geld is krap". Neemt optioneel een horizon en
  een betaaldatum mee.
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Lonen plannen

Drie skills op volgorde: weten dat de lonen gedekt zijn, het gat dichten als dat niet zo is, en dan de loonrun klaarzetten.

Ondernemers stellen hier geen twee losse vragen. "Kan ik de lonen betalen" en "zet de lonen klaar" zijn één zorg, en ze over twee sessies verdelen is hoe een loonrun om 23:00 wordt doorgegeven zonder dat iemand eerst naar het banksaldo heeft gekeken.

Argumenten lezen:

- `--horizon` (standaard `30`): prognoseperiode in dagen: 30, 60 of 90
- `--payroll-date` (optioneel): de betaaldatum van de lonen; standaard de eerstvolgende vaste betaaldatum

## Stap 1: Zijn de lonen gedekt? (cash-flow-snapshot)

Roep `cash-flow-snapshot` aan. Die is eigenaar van de prognose, de onzekerheidsmarges en de CSV-route; bouw daar hier niets van na.

- **Gaat erin:** de horizon en de betaaldatum.
- **Komt eruit:** een prognose over 30, 60 of 90 dagen, benoemde risico's, een samenvatting in de chat en een XLSX.

Zeg het oordeel eerst, in één regel: gedekt, krap, of een tekort van een genoemd bedrag op een genoemde datum.

**Goedkeuringsmoment: waar de keten heen gaat.** Zijn de lonen ruim gedekt, vraag dan of de stap met de facturen kan worden overgeslagen en je direct naar de loonrun gaat. Is er een tekort, laat het zien en wacht op een uitdrukkelijk "kijk wat we kunnen innen" voordat je aan stap 2 begint.

## Stap 2: Het gat dichten (invoice-chase)

Roep `invoice-chase` aan. Die is eigenaar van de rangorde, de toon en de manier van versturen per soort factuur.

- **Gaat erin:** het tekort en de datum waarop het valt, uit stap 1.
- **Komt eruit:** openstaande facturen op volgorde, met per factuur een herinnering in concept: via PayPal verstuurde facturen klaargezet als PayPal-herinnering, de rest als concept-mail.

Koppel de rangorde terug aan stap 1: laat zien wat er binnen de horizon binnenkomt en of dat het gat werkelijk dicht. Een herinnering die over 45 dagen betaald wordt, doet niets voor lonen van vrijdag; zeg dat. Bij consumenten geldt eerst de 14-dagenbrief voordat er incassokosten mogen worden gerekend (`../../shared/nl-fiscaal-kader.md`). Een herinnering aan een consument is dus nog geen geld op korte termijn.

**Goedkeuringsmoment: niets gaat de deur uit zonder goedkeuring.** Alleen concepten, tot de ondernemer zegt "versturen", per herinnering of voor een groep die hij aanwijst.

## Stap 3: De loonrun klaarzetten (payroll-prep)

Roep `payroll-prep` aan. Die is eigenaar van de periode, de urentotalen, de controle op afwijkingen en het boeken in de administratie.

- **Gaat erin:** de loonperiode, het personeelsbestand en het kasoordeel uit stap 1.
- **Komt eruit:** een mutatieoverzicht persoon voor persoon, elke afwijking gemeld bij de persoon waar hij bij hoort, totalen, en de loonkosten als de salarisadministratie die al heeft geleverd.

Neem stap 1 mee in plaats van opnieuw te rekenen. Als `payroll-prep` meldt of de run past, gebruikt het de prognose die deze keten al heeft gemaakt, plus wat stap 2 naar verwachting binnenhaalt.

**Goedkeuringsmoment: de meldingen, één voor één.** `payroll-prep` loopt elke afwijking apart door. Voeg ze niet samen tot één "ziet dit er goed uit?": elke melding is iemands loon.

**Goedkeuringsmoment: het overzicht zelf.** Er is in deze plugin geen directe koppeling met een salarispakket; Loket, Nmbrs en andere lopen via `build-connector` of een export. De uitkomst is een gecontroleerd mutatieoverzicht in de vorm die de salarisadministratie gebruikt, met een concept-mail als het per mail gaat. Dat is een volledige uitkomst, geen mindere. Bouw niets op een bron die medewerkers meldt maar er geen teruggeeft: `payroll-prep` stopt dan en vraagt om een export, en de keten eindigt op het overzicht, gewoon gezegd. **De salarisadministratie verloont, de ondernemer keurt goed en betaalt.**

## Stap 4: De cirkel rond

Eén samenvatting, in deze volgorde: het kasoordeel, wat er is verstuurd en aan wie, de verwachte positie als de herinneringen worden betaald, en het klaargezette mutatieoverzicht: aantal mensen, totaal aantal uren, mutaties, loonkosten als de salarisadministratie ze heeft geleverd, betaaldatum, en eventuele meldingen die open bleven.

Ruud van Dijk (fictief) ziet het in vier regels: op de 25e € 4.200 tekort, drie herinneringen verstuurd voor samen € 6.800, waarvan er naar verwachting twee binnen de periode worden betaald, mutatieoverzicht voor 9 mensen klaar voor de salarisadministratie, met nog één ontbrekende uitkloktijd bij Mark.

## Uitvoer

**Lever de samenvatting van stap 4 in de vorm die de ondernemer heeft vastgelegd, nooit standaard als markdownbestand.** Kijk naar `Output preference` in het blok `## Business context` (huisstijlregel, `../../shared/artifact-style.md`):

- **Visuele pagina (standaard):** maak de samenvatting als HTML-pagina in de huisstijl: het kasoordeel als eerste stat-tegel, de verstuurde herinneringen en hun verwachte opbrengst in tabular-nums, en de totalen van het mutatieoverzicht met een label bij elke melding die open bleef. Verwacht geld heet verwacht.
- **Voorkeur docx, md, notion of canva:** lever dezelfde inhoud in die vorm: een DOCX- of markdownbestand, een Notion-pagina via de koppeling (met een naam, nooit iets overschrijven) of een Canva-document via de Canva-koppeling (elke run een nieuw ontwerp met de datum in de naam; tabellen worden lijsten). Is Notion of Canva niet gekoppeld, val dan terug op de visuele pagina en zeg dat dat de reden is.
- **Beste vorm voor deze skill:** de visuele pagina. Dit is één scherm dat antwoord geeft op "kan ik de lonen betalen".

## Als een koppeling het niet doet

Is er geen boekhoudpakket bereikbaar (Digibloq, Moneybird, Xero of Zoho Books, of een ander via een koppeling of export), stop dan en zeg dat per categorie: de prognose is de basis van de keten. Valt een betaalkoppeling of de mailkoppeling uit, noem hem en ga door met de rest. Levert de salarisbron niets, ga dan over op de exportroute in plaats van af te breken; de ondernemer krijgt nog steeds een mutatieoverzicht dat hij kan doorgeven. Kan de loonjournaalpost niet via de koppeling worden geboekt, zeg dat in de samenvatting van stap 4 en lever de sluitende boeking voor de boekhouder om in te voeren.

## Wat je niet doet

- **Start geen verloning en doe geen betaling.** De keten zet klaar; de salarisadministratie verloont en de ondernemer betaalt. Dat blijft zo, ook als de ondernemer vraagt om door te gaan.
- **Verstuur geen herinnering en geen mutatieoverzicht zonder goedkeuring.** Concepten tot anders gezegd.
- **Sla stap 1 niet over omdat de ondernemer "zet gewoon de lonen klaar" zei.** De kascontrole kost dertig seconden en is de reden dat deze keten bestaat.
- **Reken de prognose in stap 3 niet opnieuw uit.** Eén set kasgetallen, van één plek.
- **Bundel de beoordeling van afwijkingen niet.** Eén beslissing per persoon per kwestie.
- **Bereken geen loon of loonheffing.** Loonkosten komen van de salarisadministratie, of staan er niet.
- **Zie een ontbrekende salariskoppeling niet als blokkade.** Het mutatieoverzicht is een ontworpen route.
- **Breng verwacht geld niet als ontvangen.** Verwacht is verwacht; zet dat erbij.
- **Neem nergens in de uitvoer van de keten een BSN, geboortedatum, woonadres of rekeningnummer over** (`../../shared/personal-data.md`).

## Na de keten

De lonen zijn gedekt, de herinneringen zijn verstuurd en het mutatieoverzicht staat klaar voor de salarisadministratie. De logische volgende stap is "betaal de rekeningen": `/pay-the-bills` regelt de kant van de leveranciers met hetzelfde kasbeeld op het scherm. Ook in de buurt: "kasprognose" (`cash-flow-snapshot`) om de positie te volgen terwijl de herinneringen worden betaald, en "sluit de maand af" (`/close-month`) als de periode rond is. Bied er hooguit drie aan, en sla een aanbod over dat de ondernemer deze sessie al heeft afgewezen.

## Een pakket gebruiken dat hier niet staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de ondernemer dat deze werkwijze een pakket gebruikt dat niet gekoppeld is of hier niet staat, bied dan `build-connector` aan. Die kijkt eerst in de officiële koppelingenlijst en koppelt anders via Zapier, en bouwt nooit zelf iets tegen een kale API. Is de koppeling er eenmaal, dan hoort het pakket bij deze skill zoals elke andere optionele koppeling, met dezelfde goedkeuringsmomenten.
