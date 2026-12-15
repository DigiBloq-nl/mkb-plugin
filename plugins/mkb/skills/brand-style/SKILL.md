---
name: brand-style
description: >
  Legt de huisstijl en de uitvoervoorkeur van de ondernemer vast en werkt ze
  bij; elke pagina en elk document dat de plugin maakt, volgt die daarna
  vanzelf. Haalt de huisstijl uit een geplakte websitelink of een
  omschrijving in gewone woorden (nooit een hexcode, kleurkiezer of upload),
  laat hem zien op een voorbeeldpagina, vraagt hoe de ondernemer zijn
  uitvoer wil krijgen (visuele pagina's, Word-documenten, markdown,
  Notion-pagina's, Canva-documenten of wat het beste past per skill) en
  bewaart beide in het bedrijfsprofiel. Draait binnen smb-onboard bij de
  eerste inrichting en daarna los. Gebruik als de ondernemer zegt "pas mijn
  huisstijl aan", "we hebben een nieuwe huisstijl", "andere kleuren",
  "laat de rapporten op onze nieuwe stijl lijken", "geef me rapporten op een
  andere manier", "ik wil liever Word-bestanden", of iets anders over hoe wat
  de plugin oplevert eruitziet of wordt aangeleverd.
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Huisstijl

Eén plek waar de ondernemer bepaalt hoe alles eruitziet en hoe alles wordt
aangeleverd. Eén keer ingesteld bij de start, daarna op elk moment met één
zin te veranderen.

## Stap 1: laat zien wat er nu staat

Lees het blok `## Business context`. Staan Brand colors, Logo of Output
preference er al, vertel ze dan eerst in gewone woorden terug: "Op dit moment
gebruiken je pagina's donkergroen en crème met je blaadjeslogo, en je krijgt
visuele pagina's. Wat verandert er?" Een ondernemer die één ding aanpast,
hoeft de rest niet opnieuw te beantwoorden.

Staat er nog niets (eerste keer, meestal binnen `smb-onboard`), ga dan direct
naar het vastleggen.

## Stap 2: leg de huisstijl vast, zonder gedoe

Twee routes, allebei bijna gratis voor de ondernemer:

- **Een websitelink.** Haal de site op (WebFetch) en haal de URL van het logo,
  de belangrijkste huisstijlkleuren (uit de CSS, het thema of de
  voorbeeldafbeelding voor sociale media) en de slogan eruit. De ondernemer
  plakt alleen de link. Uitleg in
  [`../smb-onboard/reference/website-research.md`](../smb-onboard/reference/website-research.md).
- **Een omschrijving in gewone woorden.** "Bosgroen en crème", "marineblauw
  en warm grijs", "zoals een modern advocatenkantoor". Vertaal de woorden zelf
  naar echte kleuren.

**Vraag nooit om hexcodes, kleurkiezers of bestanden.** Een huisstijl kost
één geplakte link of één gesproken zin, meer niet. "Overslaan" is altijd een
antwoord en betekent de strakke standaardstijl.

## Stap 3: eerst een voorbeeld, dan bewaren

Maak een kleine voorbeeldpagina als HTML-pagina in de huisstijl
(`../../shared/artifact-style.md`) met de voorgestelde kleuren toegepast: een
titel, één cijfertegel, een korte tabel en een statuslabel, zodat de
ondernemer de stijl op echte onderdelen ziet en niet op een kleurstaal. Stel
één vraag: "Klopt dit?"

Wil hij iets anders ("donkerder groen", "minder crème"), pas het dan aan en
laat het opnieuw zien. Deze ronde is goedkoop; een verkeerde stijl op elke
toekomstige pagina niet.

## Stap 4: vraag hoe de uitvoer moet binnenkomen

De keuze uit zes, als meerkeuzevraag (sla over als de ondernemer alleen
kleuren kwam aanpassen en de voorkeur al bewaard is):

1. **Visuele pagina's**: opgemaakte pagina's die je hier direct bekijkt (de standaard)
2. **Word-documenten**: DOCX-bestanden om te downloaden
3. **Markdown**: platte .md-bestanden om te downloaden
4. **Notion**: pagina's in de eigen Notion-werkruimte (vraagt de Notion-koppeling; vraag waar in de werkruimte ze moeten komen)
5. **Canva**: Canva-documenten in het eigen Canva-account (vraagt de Canva-koppeling; is die gekoppeld, draai dan `list-brand-kits` en vraag één keer welke brand kit moet worden toegepast, of geen; zo niet, dan vraagt de eerste skill die naar Canva levert het)
6. **Wat het beste past per skill**: elke skill kiest wat bij zijn taak past

Bewaar het antwoord letterlijk als een van: `visual artifacts`, `docx`, `md`,
`notion`, `canva`, `best for skill`. Kiest de ondernemer Notion of Canva en is
die koppeling er niet, bewaar het dan toch, zeg dat de uitvoer terugvalt op
visuele pagina's tot de koppeling er is, en bied aan te helpen met koppelen.

## Stap 5: bewaren, met goedkeuring

Laat zien wat er wordt bewaard (Website, Brand colors, Logo, Output
preference, en Canva brand kit met naam en id als de voorkeur Canva is) en
wacht op het "ja". Werk daarna alleen die velden bij in het blok
`## Business context`, met precies de veldnamen uit
[`../smb-onboard/reference/onboard-checklist.md`](../smb-onboard/reference/onboard-checklist.md).
Raak de andere velden nooit aan en overschrijf nooit stilletjes.

Sluit af met het effect, niet met de techniek: "Klaar. Elke pagina en elk
document gebruikt vanaf nu de nieuwe stijl."

## Wat je niet doet

- **Vraag niet om hexcodes, kleurkiezers of uploads.** Eén link of één zin,
  altijd.
- **Doe niet het hele kennismakingsgesprek opnieuw.** Deze skill verandert
  uiterlijk en aanlevering, verder niets. Een ondernemer die zegt "pas mijn
  huisstijl aan", meldt zich niet opnieuw aan voor de startbegeleiding.
- **Bewaar niets zonder voorbeeld en zonder "ja".** Een stijl die op elke
  toekomstige pagina komt, verdient één bevestiging.
- **Pas oude documenten niet aan.** De wijziging geldt vanaf nu; beweer nooit
  dat eerdere documenten zijn bijgewerkt.

## Na het bijwerken

Eén regel over wat er veranderde. De logische volgende stap is het meteen
zien: bied "maandagoverzicht" (`/monday-brief`) of "hoe gaat het met de zaak?"
(`business-pulse`) aan, zodat de eerste pagina in de nieuwe stijl direct
komt. Nooit meer dan drie aanbiedingen; herhaal nooit een aanbod dat deze
sessie is afgeslagen.
