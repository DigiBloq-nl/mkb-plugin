---
name: tax-season-organizer
description: >
  Maakt de jaarafsluiting en de voorbereiding van de aangifte
  inkomstenbelasting (eenmanszaak, vof) of vennootschapsbelasting (bv) klaar
  voor de accountant, zonder fiscaal advies en zonder belastingberekening.
  Haalt jaarcijfers uit het boekhoudpakket (Digibloq, Moneybird, Xero of Zoho
  Books, of e-Boekhouden en Exact Online via build-connector of export), loopt
  de afsluitposten na, verzamelt wat de accountant nodig heeft (uren,
  investeringen, voorlopige aanslagen, rekening-courant dga) en maakt een
  overzicht van betalingen aan zzp'ers en derden. Elke belastingvraag gaat
  eerst naar /tax-prep, dat controleert of de boeken dicht zijn. Gebruik deze
  skill alleen direct als de ondernemer zegt dat de boeken over het jaar al
  dicht zijn: "de boeken zijn dicht, maak de jaarafsluiting", "zet alles klaar
  voor de aangifte inkomstenbelasting", "wat heeft de accountant nodig voor de
  VPB" of "alleen het overzicht van de zzp'ers die ik heb betaald".
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Jaarafsluiting en voorbereiding IB of VPB

> **Kader:** deze skill maakt voorbereidend materiaal voor de accountant, geen fiscaal
> advies. Zeg dat vroeg, en zet elke aanname neer zodat de accountant kan bijsturen. De
> regels en markeringen komen uit `../../shared/nl-fiscaal-kader.md`.

## Snel overzicht

Bepaal de rechtsvorm, haal de jaarcijfers op, loop de afsluitposten na, verzamel wat de
accountant nodig heeft, en lever een gestructureerd stuk waar de accountant direct mee
verder kan.

```
Ondernemer: "maak alles klaar voor de aangifte inkomstenbelasting"
→ Rechtsvorm uit de bedrijfscontext: eenmanszaak
→ Winst-en-verliesrekening en balans over het boekjaar uit de administratie
→ Afsluitposten nalopen: afschrijvingen, voorraad, overlopende posten, privé, btw over het jaar
→ Gegevens voor de IB verzamelen: urenregistratie, investeringen, voorlopige aanslagen
→ Uitvoer: "Jaaroverzicht 2026 voor de accountant: 4 open vragen, 2 ontbrekende stukken"

Ondernemer: "wat heeft de accountant nodig voor de VPB van de bv"
→ Rechtsvorm: bv
→ Jaarcijfers, afsluitposten
→ Extra: rekening-courant met de dga, gebruikelijk loon in de salarisadministratie, dividendbesluiten, voorlopige aanslag VPB
→ Uitvoer: jaarafsluitingspakket bv met vragenlijst
```

**Deze skill rekent geen belasting uit.** Geen IB, geen VPB, geen voorlopige aanslag, geen
aftrekpost. Ze telt op wat in de administratie staat en laat zien wat ontbreekt.

## Stap 0: Controleer eerst het land

Beide paden zijn gebouwd voor de Nederlandse aangifte. Lees `Country` uit het blok
`## Business context` (regel: `../../shared/currency-and-locale.md`). Ontbreekt het, vraag het.

- **NL:** ga door naar Rechtsvorm bepalen.
- **Iets anders:** zeg het in één regel en stop de Nederlandse route: *"De jaarafsluiting hier
  is gebouwd voor de Nederlandse IB en VPB. Je administratie staat in België, dus ik maak een
  afgesloten jaarpakket voor je boekhouder in plaats van een Nederlandse voorbereiding."* Bied
  daarna `/close-month` aan voor de maanden die nog open staan. Zet geen Nederlandse begrippen
  op een buitenlands bedrijf.

Elk bedrag in de uitvoer staat in de valuta van het bedrijf, in Nederlandse notatie.

## Rechtsvorm bepalen

Lees de rechtsvorm uit de bedrijfscontext of de gegevens van de administratie:

- **Eenmanszaak of vof:** pad 1, voorbereiding inkomstenbelasting.
- **Bv:** pad 2, voorbereiding vennootschapsbelasting.
- **Iets anders** (stichting, vereniging, cv, een holding met werkmaatschappijen): maak alleen
  de gedeelde jaarafsluiting en zet de rechtsvorm als eerste vraag voor de accountant.

Staat het nergens, vraag het: "Is je bedrijf een eenmanszaak, een vof of een bv?" Neem het
nooit aan; de hele vragenlijst hangt ervan af.

Vraagt de ondernemer alleen om het overzicht van betalingen aan derden, ga dan direct naar
onderdeel C.

---

## A. Gedeelde jaarafsluiting (beide paden)

### 1. Jaarcijfers ophalen

Haal uit het gekoppelde boekhoudpakket (gelijkwaardig, `../../shared/connector-neutrality.md`)
de winst-en-verliesrekening over het boekjaar en de balans per einde boekjaar. Lees het boekjaar
uit de administratie; het is niet altijd het kalenderjaar. Hoe je dat per pakket doet, staat in
[reference/connector-queries.md](reference/connector-queries.md).

Is er geen koppeling, vraag dan om een export van de winst-en-verliesrekening, de balans en de
grootboekmutaties over het jaar (CSV of Excel).

### 2. Afsluitposten nalopen

Loop de lijst in [reference/calculation-assumptions.md](reference/calculation-assumptions.md)
na. Per post: wat de administratie zegt, of het er is, en wat er ontbreekt. De belangrijkste:

- **Aansluitingen:** bank, kas, debiteuren en crediteuren op het einde van het jaar.
- **Btw over het jaar:** het saldo van de btw-rekeningen tegenover de som van de ingediende
  aangiften over de tijdvakken van het jaar. Een verschil kan een correctie vragen; laat dat
  beoordelen.
- **Vaste activa en afschrijvingen:** is de afschrijving over het jaar geboekt, en zijn er
  investeringen of verkopen van bedrijfsmiddelen die nog niet op de activastaat staan?
- **Voorraad en onderhanden werk:** is er een telling of waardering per einde jaar?
- **Overlopende posten:** vooruitbetaalde kosten, nog te betalen kosten, nog te factureren omzet.
- **Privé:** onttrekkingen en stortingen (eenmanszaak, vof) of de rekening-courant met de dga
  (bv), en privégebruik van zakelijke middelen zoals de auto.
- **Debiteuren die waarschijnlijk niet betalen:** noem ze; of er een voorziening komt, beslist
  de accountant.

**Gate:** geen voor het maken van het overzicht. Er wordt niets geboekt zonder dat de ondernemer
het per boeking goedkeurt; voorstellen voor afsluitboekingen staan als concept in het pakket.

---

## B1. Pad 1: voorbereiding inkomstenbelasting (eenmanszaak, vof)

Verzamel wat de accountant voor de aangifte nodig heeft, zonder iets uit te rekenen:

1. **Winst volgens de administratie** over het boekjaar, met de aannames uit A.
2. **Urenregistratie.** Ondernemersaftrekken hangen onder meer af van het urencriterium
   (`../../shared/nl-fiscaal-kader.md`, met `[te controleren]`). Vraag of de ondernemer een
   urenregistratie heeft en lever die mee. Reken niet uit of het criterium wordt gehaald als
   de registratie onvolledig is; zeg wat ontbreekt.
3. **Investeringen in het jaar:** omschrijving, datum, bedrag exclusief btw, uit de
   administratie. Welke regelingen daarbij horen, beoordeelt de accountant.
4. **Voorlopige aanslagen:** welke de ondernemer heeft ontvangen en betaald, uit de bank of
   uit de brieven van de Belastingdienst die hij aanlevert. Nooit zelf een bedrag invullen.
5. **Vof:** de winstverdeling volgens de vof-overeenkomst. Vraag de overeenkomst of de
   afspraak; verzin geen verdeling.
6. **Privé:** onttrekkingen en stortingen over het jaar, en privégebruik van de auto of andere
   zakelijke middelen als dat speelt.

## B2. Pad 2: voorbereiding vennootschapsbelasting (bv)

1. **Resultaat volgens de administratie** over het boekjaar, met de aannames uit A.
2. **Rekening-courant met de dga:** beginsaldo, mutaties en eindsaldo. Een groot of oplopend
   saldo is een vraag voor de accountant.
3. **Gebruikelijk loon:** staat er voor de dga een loon in de salarisadministratie over het
   jaar? Reken niet uit of het hoog genoeg is; zet het als vraag.
4. **Dividend:** uitkeringen in het jaar, met de datum van het besluit als de ondernemer dat
   heeft. Daarbij horen eigen aangifteverplichtingen; laat dat de accountant beoordelen.
5. **Voorlopige aanslag VPB:** ontvangen en betaald, uit bank of brieven, nooit zelf ingevuld.
6. **Groepsstructuur:** is de bv onderdeel van een holding of heeft ze deelnemingen? Vraag het,
   neem het niet aan.
7. **Jaarrekening:** een bv moet een jaarrekening bij de KvK deponeren; de termijn en de vorm
   zijn `[te controleren]` met de accountant.

---

## C. Overzicht betalingen aan zzp'ers en andere derden

Voor beide paden nuttig: de accountant kijkt ernaar voor de aangifte, voor de vraag of een
opdrachtrelatie geen dienstverband is, en voor een eventuele opgaaf van betalingen aan derden
als de Belastingdienst daarom heeft gevraagd `[te controleren]`.

1. **Betalingen ophalen** uit elke gekoppelde bron: betalingen voor diensten aan personen en
   bedrijven over het boekjaar. Geen goederen, terugbetalingen of overboekingen tussen eigen
   rekeningen. Bronnen: het boekhoudpakket, PayPal (verstuurde zakelijke betalingen), Stripe
   (overboekingen naar externe rekeningen), of een export. Details in
   [reference/connector-queries.md](reference/connector-queries.md).
2. **Optellen per relatie.** Voeg samen over de bronnen, en voeg namen nooit automatisch samen:
   "J. de Boer" en "De Boer Ontwerp" gaan als mogelijke dubbele naar een mens.
3. **Gegevens per relatie:** KvK-nummer en btw-identificatienummer aanwezig of niet, uit de
   relatiegegevens in het pakket. Markeer:
   - aanwezig (beide nummers in de relatiegegevens)
   - ontbreekt (een of beide nummers niet gevonden: opvragen)
   - onbekend (niet uit de beschikbare gegevens te halen)
4. **Geen drempel verzinnen.** Toon alle relaties met hun totaal, gesorteerd van hoog naar
   laag. Een grens voor wat telt, komt van de accountant.

---

## Grenzen

- **Noem het boekjaar in elke uitvoer.**
- **Geen fiscaal advies.** Open elk stuk met: "Voorbereid ter controle door je accountant. Dit
  is geen fiscaal advies." In de kop van het document, niet alleen in de chat.
- **Geen belastingberekening.** Geen IB, VPB, voorlopige aanslag, aftrekpost of heffingskorting.
  Een bedrag dat uit de administratie komt, heet "volgens de administratie".
- **Geen getallen buiten het kader.** Een grens, percentage of termijn die niet in
  `../../shared/nl-fiscaal-kader.md` of in een stuk van de ondernemer staat, noem je niet; staat
  hij er met `[te controleren]`, neem die markering over.
- **Zet elke aanname neer.** Rechtsvorm, boekjaar, open posten, privégebruik: de accountant stuurt
  bij met die knoppen.
- **Voeg relaties niet automatisch samen.** Meld mogelijke dubbelen.
- **Dien niets in en boek niets zonder goedkeuring.** De uitvoer is voorbereiding.
- **Neem geen BSN, volledig rekeningnummer of creditcardnummer over** in het pakket, de chat of
  een pagina (`../../shared/personal-data.md`). KvK- en btw-nummers van zakelijke relaties mogen
  in het overzicht voor de accountant.

## Meer bronnen

- **De salarisadministratie** (Loket, Nmbrs of de accountant, via een export of `build-connector`):
  de loonjournaalposten over het jaar, het gebruikelijk loon van de dga, en het jaaroverzicht van
  de loonaangiften. Daarmee sluiten de loonkosten in de administratie aan op wat is aangegeven.
- **Xero en Zoho Books:** zie [reference/connector-queries.md](reference/connector-queries.md).
- **PayPal en Stripe:** voor de betalingen aan derden en om de omzet uit betaalplatforms aan te
  sluiten op de administratie.

Zelfde aanpak, zelfde pakket voor de accountant. Meer bronnen, minder aannames.

## Uitvoer

**Lever het pakket in de vorm die de ondernemer heeft vastgelegd, nooit standaard als markdownbestand.** Kijk naar `Output preference` in het blok `## Business context` (huisstijlregel, `../../shared/artifact-style.md`):

- **Visuele pagina (standaard):** maak de samenvatting als HTML-pagina in de huisstijl: het resultaat volgens de administratie en het aantal open vragen als stat-tegels, de afsluitposten als rijen met een statuslabel (rond, ontbreekt, te beoordelen), de ontbrekende stukken met een label per regel, en het boekjaar bovenaan. Open met de regel "geen fiscaal advies". De stukken voor de accountant houden de opbouw uit `reference/output-formats.md`.
- **Voorkeur docx, md, notion of canva:** lever dezelfde inhoud in die vorm: een DOCX- of markdownbestand, een Notion-pagina via de koppeling (met een naam, nooit iets overschrijven) of een Canva-document via de Canva-koppeling (elke run een nieuw ontwerp met de datum in de naam; tabellen worden lijsten). Is Notion of Canva niet gekoppeld, val dan terug op de visuele pagina en zeg dat dat de reden is.
- **Beste vorm voor deze skill:** de visuele pagina. Dit is een statuspagina boven stukken die naar de accountant gaan.

Gaat het pakket per mail naar de accountant, zet het dan als concept klaar aan het adres dat de
ondernemer opgeeft of dat in eerdere mail staat. Verzin geen adres; de ondernemer verstuurt.

## Na het pakket

Het jaarpakket ligt klaar voor de accountant, met de aannames erbij. De logische volgende stap is "sluit de maand af": `/close-month` houdt het nieuwe jaar op aangesloten cijfers in plaats van losse bankmutaties. Ook in de buurt: "kasprognose" (`cash-flow-snapshot`) om te zien of een te verwachten aanslag past, en "wie moet mij nog betalen" (`invoice-chase`) als er geld binnen moet komen. Bied er hooguit drie aan, en sla een aanbod over dat de ondernemer deze sessie al heeft afgewezen.

## Referentiebestanden

- [reference/calculation-assumptions.md](reference/calculation-assumptions.md): afsluitposten, uitgangspunten en wat de skill bewust niet doet
- [reference/output-formats.md](reference/output-formats.md): opbouw van het jaaroverzicht IB, het jaarafsluitingspakket bv en het overzicht betalingen aan derden
- [reference/connector-queries.md](reference/connector-queries.md): gegevens ophalen per boekhoudpakket (Digibloq, Moneybird, Xero, Zoho Books, en e-Boekhouden en Exact Online via export), PayPal en Stripe
- [reference/gotchas.md](reference/gotchas.md): goede en foute patronen bij veelvoorkomende fouten
- [reference/examples/jaaroverzicht-eenmanszaak.md](reference/examples/jaaroverzicht-eenmanszaak.md): uitgewerkt voorbeeld voor een eenmanszaak
- [reference/examples/jaarafsluiting-bv.md](reference/examples/jaarafsluiting-bv.md): uitgewerkt voorbeeld voor een bv

## Een pakket gebruiken dat hier niet staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de ondernemer dat deze werkwijze een pakket gebruikt dat niet gekoppeld is of hier niet staat, bied dan `build-connector` aan. Die kijkt eerst in de officiële koppelingenlijst en koppelt anders via Zapier, en bouwt nooit zelf iets tegen een kale API. Is de koppeling er eenmaal, dan hoort het pakket bij deze skill zoals elke andere optionele koppeling, met dezelfde goedkeuringsmomenten.
