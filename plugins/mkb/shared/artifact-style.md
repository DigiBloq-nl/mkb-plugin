> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Paginastijl: de huisstijl

**Gedeeld in de hele plugin.** Eén visueel systeem, zodat elke pagina die een
skill maakt eruitziet als hetzelfde product en niet als zesenveertig
verschillende. Lees dit voordat je een HTML-pagina (artifact) bouwt; bedenk
niet per skill een nieuw kleurenpalet.

**Het gaat niet om versiering.** Dit zijn werkinstrumenten voor een
mkb-ondernemer: een bellijst, een kasoverzicht, een bestellijst. Verzorgd en
leesbaar gaat boven opvallend. Geen grote kopbanners, geen
marketingverlopen, geen missie-statements. Een grootboek, geen landingspagina.

**Bedragen volgen de valuta van de ondernemer.** Elk bedrag op een pagina staat
in de valuta van het bedrijf, voor een Nederlands bedrijf in euro met
Nederlandse notatie (`€ 1.240`, `€ 18.400,00`), gelezen uit het blok
`## Business context` volgens `shared/currency-and-locale.md`. De bedragen in
de voorbeelden hieronder laten de vorm zien, niet een standaard.

---

## Wanneer een pagina zinvol is

Niet elke run heeft er een nodig. Maak een pagina als de uitvoer iets is waar
de ondernemer **op terugkomt, wat hij afdrukt, aan iemand doorgeeft of waaruit
hij kopieert**: een overzicht, een bellijst, een checklist, aanbevelingen met
tekst om over te nemen. Sla hem over voor één getal of een antwoord van één
regel; dan is het chatantwoord het resultaat en is een pagina rond één zin
ruis.

**De pagina is een aanvulling, nooit een vervanging.** De ondernemer krijgt
nog steeds het korte antwoord in de chat. De pagina is voor het volledige
beeld.

**De opgeslagen voorkeur van de ondernemer gaat voor de standaard.** Kijk in
het blok `## Business context` naar de regel `Output preference` (vastgelegd
tijdens `smb-onboard`). Zes waarden:

- `visual artifacts` (of afwezig): de pagina in huisstijl, de standaard.
- `docx`: lever een Word-document (DOCX) in plaats van de pagina, en zeg
  waarom.
- `md`: lever een markdownbestand in plaats van de pagina, en zeg waarom.
- `notion`: maak het resultaat als Notion-pagina via de Notion-koppeling, op
  de plek die de ondernemer koos, en zeg waarom. Een pagina maken is een
  schrijfactie: noem de bestemming voordat je hem maakt, en overschrijf nooit
  een bestaande pagina. Is Notion deze run niet gekoppeld, zeg dat en val
  terug op de pagina in huisstijl; houd het resultaat niet tegen.
- `canva`: maak het resultaat als Canva Doc via de Canva-koppeling. Dat gaat
  in twee aanroepen: `generate-design` met ontwerptype `doc`, letterlijk aan,
  en de volledige inhoud in de query (dat geeft kandidaten, geen ontwerp),
  daarna `create-design-from-candidate` op de eerste kandidaat, wat het
  ontwerp-id en de link teruggeeft die je doorgeeft. Biedt de koppeling
  `create-design`, gebruik dat dan in plaats van dat paar. Het is altijd een
  nieuw ontwerp, nooit een wijziging van een bestaand. Om het een naam te
  geven open je een transactie met `read-design`, pas je één bewerking
  `update_title` toe in `edit-design` (paginatitel, bedrijf, datum) en commit
  je, zodat runs nooit botsen. Een Canva Doc kent alleen koppen, alinea's,
  vet, cursief en lijsten: zet elke tabel om in een lijst met één regel per
  rij, en laat grafieken, afbeeldingen en links weg. Huisstijlpakket (brand
  kit): de eerste keer dat een skill naar Canva levert, voer je
  `list-brand-kits` uit, vraag je één keer welk pakket je toepast (of geen),
  en leg je naam en id vast in de regel `Canva brand kit` van het profiel;
  latere runs geven dat id mee als `brand_kit_id` zonder te vragen. Is Canva
  deze run niet gekoppeld, zeg dat en val terug op de pagina in huisstijl;
  houd het resultaat niet tegen.
- `best for skill`: de skill beslist per resultaat. Een overzicht of scherm
  wordt een pagina; alles wat wordt ingediend, afgedrukt of elders bewerkt
  (een offerte, een subsidieaanvraag, een contract met wijzigingen) wordt het
  documentformaat dat de skill al noemt.

Een losse vraag ("geef me dit als Word-document") gaat altijd voor de
opgeslagen voorkeur, alleen voor die run.

**Eén pagina, één resultaat: lever de HTML nooit twee keer.** Om de pagina te
bouwen schrijf je misschien eerst een HTML-bestand; dat is steigerwerk, geen
resultaat. Publiceer de pagina en stop. Bied hetzelfde .html-bestand niet ook
als download of bijlage aan. Een ondernemer die zowel een pagina als een
identieke HTML-download krijgt, moet uitzoeken welke de echte is, en het
antwoord is altijd de pagina. Het enige bestand dat naast een pagina gaat, is
een echt ander formaat dat de skill al belooft (een XLSX-werkmap, een
DOCX met wijzigingen, een PDF-pakket). Een tweede kopie van dezelfde pagina in
een andere verpakking hoort daar niet bij.

---

## Huisstijlwaarden: standaard, per bedrijf te vervangen

Elke kleur en elk lettertype hieronder is een CSS custom property. **Is de
eigen huisstijl van het bedrijf bekend** (kleuren en logo van de website,
opgehaald tijdens `smb-onboard` en opgeslagen in het blok `## Business context`
van het sessiegeheugen, velden Website, Brand colors en Logo), vervang dan de
kleurwaarden door die van het bedrijf. **Is die niet bekend**, dan geldt de
standaard zoals hij is. Hoe dan ook veranderen de onderdelen hieronder nooit;
alleen de waarden.

**Een opgeslagen huisstijl geldt automatisch voor elke pagina.** Zodra het blok
`## Business context` Brand colors heeft (en eventueel een Logo), gebruikt
elke pagina van elke skill die. De ondernemer stelt het één keer in bij de
start en nooit per pagina. Het vastleggen van die huisstijl is de taak van
`smb-onboard` en moet moeiteloos blijven: een geplakte websitelink of een
omschrijving in gewone woorden ("bosgroen en crème"), nooit een hexcode,
kleurkiezer of upload.

```css
:root {
  /* House default palette: override with brand colors when known */
  --ink: #17211F;        /* primary text, warm near-black */
  --paper: #F4F3EE;      /* page background, cool stone, not cream */
  --paper-raised: #FFFFFF; /* card surfaces sitting on --paper */
  --line: #DEDCD1;       /* hairline borders and rules */
  --accent: #0B6B5C;     /* primary accent: confident ledger-teal */
  --accent-soft: #E4EFEC; /* accent tint for pill backgrounds, highlights */
  --amber: #B9781F;      /* secondary accent: "review this" signal */
  --amber-soft: #F6EBDA;

  /* Semantic: separate from the accent, never repurposed for branding */
  --good: #2E7D4F;
  --good-soft: #E4F0E8;
  --warn: #B9781F;
  --warn-soft: #F6EBDA;
  --critical: #B3392C;
  --critical-soft: #FBEAE7;

  /* Type: override the family names when the business has its own */
  --font-display: 'Zilla Slab', Georgia, 'Times New Roman', serif;
  --font-body: 'Public Sans', -apple-system, BlinkMacSystemFont, sans-serif;
  --font-mono: 'IBM Plex Mono', 'SF Mono', Consolas, monospace;
}

@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --ink: #EDEAE2;
    --paper: #14201C;
    --paper-raised: #1B2A25;
    --line: #2C3A34;
    --accent: #4FBFA5;
    --accent-soft: #1E332C;
    --amber: #E0A559;
    --amber-soft: #362A16;
    --good: #6FCB94;
    --good-soft: #1D3226;
    --warn: #E0A559;
    --warn-soft: #362A16;
    --critical: #E37B6B;
    --critical-soft: #3A211C;
  }
}

:root[data-theme="dark"] {
  --ink: #EDEAE2;
  --paper: #14201C;
  --paper-raised: #1B2A25;
  --line: #2C3A34;
  --accent: #4FBFA5;
  --accent-soft: #1E332C;
  --amber: #E0A559;
  --amber-soft: #362A16;
  --good: #6FCB94;
  --good-soft: #1D3226;
  --warn: #E0A559;
  --warn-soft: #362A16;
  --critical: #E37B6B;
  --critical-soft: #3A211C;
}
```

**Lettertypen komen van Google Fonts**, de enige host die de
artifact-sandbox toestaat:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Zilla+Slab:wght@500;600&family=Public+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@500&display=swap" rel="stylesheet">
```

Staat het eigen lettertype van het bedrijf niet op Google Fonts, houd dan de
standaard aan in plaats van tegen de CSP te vechten. Een goed vervangend
lettertype dat werkt, is beter dan een lettertype dat stilletjes niet laadt.

**Huisstijl ophalen tijdens de start.** Als `smb-onboard` de website van het
bedrijf leest (zie de werkwijze van die skill), haal dan de belangrijkste
achtergrond- en accentkleuren op en elk lettertype dat de site opgeeft. Laat
de ondernemer zien wat je vond (*"Je site gebruikt een donkergroen en een
schreefletter. Zal ik je rapporten daarop laten aansluiten?"*) en pas het
alleen toe na een ja. Sla de waarden op in het blok `## Business context`
(velden Brand colors en Logo, plus een regel Brand font als er een bruikbaar
lettertype is gevonden), zodat elke skill dezelfde waarden leest zonder ze
opnieuw af te leiden.

---

## Typografie

- **Display** (`--font-display`) alleen voor paginatitels en sectiekoppen.
  Gewicht 600, `text-wrap: balance`, nooit voor lopende tekst.
- **Body** (`--font-body`) voor alles wat als tekst wordt gelezen.
- **Mono** (`--font-mono`) voor elk getal in een kolom: bedragen, aantallen,
  datums in een tabel. Combineer met `font-variant-numeric: tabular-nums`.

Houd een vaste schaal aan:

```css
--text-xs: 0.75rem;   --text-sm: 0.875rem;  --text-base: 1rem;
--text-lg: 1.125rem;  --text-xl: 1.375rem;  --text-2xl: 1.75rem;
--text-3xl: 2.25rem;  /* the one big number on a dashboard, sparingly */
```

---

## Opmaak: het grootboekkaartpatroon

Inhoud staat in panelen met een rand (`--paper-raised` op `--paper`, `1px
solid var(--line)`, `border-radius: 6px`: een kleine, bewuste afronding, niet
overal standaard `rounded-lg`). Panelen stapelen met `gap`, niet met marge.
Brede tabellen krijgen een eigen omhulling met `overflow-x: auto`, zodat de
pagina nooit zijwaarts scrolt.

```css
.panel {
  background: var(--paper-raised);
  border: 1px solid var(--line);
  border-radius: 6px;
  padding: 1.5rem;
}
.page {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
  max-width: 840px;
  margin: 0 auto;
  padding: 2rem 1.5rem;
}
```

---

## Onderdelen

### Kop

Elke pagina begint hetzelfde: de bedrijfsnaam (of de pluginnaam als die nog
niet bekend is), de taak van de pagina in één regel, en wanneer hij is
gemaakt. Geen banner, geen illustratie.

```html
<header class="page-header">
  <div class="brand-mark">VD</div>
  <div>
    <h1>Kasstroom in beeld</h1>
    <p class="meta">Installatiebedrijf Van Dijk · Gemaakt op 21-08-2026</p>
  </div>
</header>
```

`.brand-mark` is een monogram van twee letters op `--accent-soft`, tekst in
`--accent`, letter `--font-display`: op elke pagina dezelfde vorm, met de
initialen van de bedrijfsnaam.

### Kerncijfer

Het ene getal dat ertoe doet, groot, met een regel uitleg in gewone woorden
eronder, niet alleen een label.

```html
<div class="stat-tile">
  <div class="stat-figure">€ 18.240</div>
  <div class="stat-label">Beschikbaar saldo</div>
  <p class="stat-context">Ongeveer 11 weken vooruit bij de huidige uitgaven.</p>
</div>
```

`.stat-figure` gebruikt `--font-mono`, `--text-3xl`, `tabular-nums`. De
uitlegregel maakt het nuttig: een getal alleen is geen antwoord.

### Statuslabel

Een klein stempelachtig label, geen ronde pil: rechthoekig met een kleine
afronding, hoofdletters, iets ruimere letterafstand. Alleen de semantische
kleuren.

```html
<span class="status status--good">Op schema</span>
<span class="status status--warn">Nakijken</span>
<span class="status status--critical">Te laat</span>
```

```css
.status {
  display: inline-block;
  padding: 0.15rem 0.55rem;
  border-radius: 3px;
  font: 600 var(--text-xs) var(--font-body);
  text-transform: uppercase;
  letter-spacing: 0.04em;
}
.status--good { background: var(--good-soft); color: var(--good); }
.status--warn { background: var(--warn-soft); color: var(--warn); }
.status--critical { background: var(--critical-soft); color: var(--critical); }
```

### Tabel

Dunne scheidingslijnen tussen rijen, geen zwaar raster. Getallen rechts
uitgelijnd in `--font-mono`. Omhul met `.table-scroll` voor de breedte.

```html
<div class="table-scroll">
  <table>
    <thead><tr><th>Klant</th><th>Bedrag</th><th>Dagen te laat</th></tr></thead>
    <tbody>
      <tr><td>Jansen &amp; Bakker</td><td class="num">€ 1.240,00</td><td class="num">14</td></tr>
    </tbody>
  </table>
</div>
```

### Kopieerblok

Voor tekst die de ondernemer elders plakt: een SEO-verbetering, een concept
voor een mail, een vacaturetekst. De knop kopieert via de Clipboard API, met
handmatig selecteren als terugval als de sandbox dat blokkeert (test het, ga
er niet van uit dat het altijd werkt).

```html
<div class="copy-block">
  <button class="copy-btn" onclick="copyBlock(this)">Kopiëren</button>
  <pre>Zet dit in de titel van je homepage: "Installatiebedrijf Van Dijk | Cv-ketel storing? Dezelfde dag geholpen in regio Utrecht"</pre>
</div>
<script>
function copyBlock(btn) {
  const text = btn.nextElementSibling.textContent;
  const done = () => { btn.textContent = 'Gekopieerd'; setTimeout(() => btn.textContent = 'Kopiëren', 1500); };
  if (navigator.clipboard?.writeText) {
    navigator.clipboard.writeText(text).then(done).catch(() => fallbackSelect(btn));
  } else {
    fallbackSelect(btn);
  }
}
function fallbackSelect(btn) {
  const range = document.createRange();
  range.selectNodeContents(btn.nextElementSibling);
  const sel = window.getSelection();
  sel.removeAllRanges();
  sel.addRange(range);
  btn.textContent = 'Geselecteerd: druk op Cmd/Ctrl+C';
}
</script>
```

### Checklist met voortgang

Voor een maandafsluiting of een lijst startstappen. De telling volgt uit de
items, nooit met de hand getypt, zodat hij niet uit de pas kan lopen.

```html
<div class="checklist">
  <p class="checklist-progress">3 van 9 klaar</p>
  <label><input type="checkbox" checked disabled> Bankmutaties afgeletterd</label>
  <label><input type="checkbox" disabled> Loonjournaal geboekt</label>
</div>
```

### Voettekst

Elke pagina eindigt hetzelfde: rustig, klein, `--text-xs`, in de kleur
`--line`:

```html
<footer class="page-footer">Gemaakt met <strong>Kasstroom in beeld</strong> · MKB-assistent</footer>
```

---

## Altijd beide thema's

Volg de opbouw van de waarden hierboven precies: kale `:root` voor licht, de
media query `prefers-color-scheme` afgeschermd met `:not([data-theme="light"])`,
en `:root[data-theme="dark"]` met dezelfde waarden, zodat een expliciete
schakelaar in beide richtingen wint. Elk onderdeel leest zijn kleuren uit de
waarden, nooit een losse hexcode in een onderdeelregel, zodat één punt
(huisstijlkleuren of het donkere blok) de hele pagina goed inkleurt.

---

## Wat niet

- **Lever de pagina niet twee keer.** Publiceer de pagina; geef dezelfde
  inhoud nooit ook als los .html-bestand. Eén pagina, één resultaat.
- **Bedenk geen nieuw palet per skill.** Elke pagina gebruikt deze waarden.
  Een eenmalige stijl ondermijnt het hele idee van een huisstijl.
- **Geen banner, illustratie of marketingtekst.** Dit zijn werkinstrumenten,
  geen verkooppraatjes.
- **Sla de donkere modus niet over.** De helft van de regels hierboven is er
  om een onleesbare pagina in het andere thema te voorkomen.
- **Ga er niet van uit dat de Clipboard API werkt.** De sandbox kan hem
  blokkeren: test het en lever de terugval mee.
- **Laat deze regel de SKILL.md-bestanden niet laten groeien.** De
  opleverstap van een skill is één regel: "Toon het resultaat in de
  huisstijl (`../../shared/artifact-style.md`)", met de onderdelen bij naam.
  Alle CSS en details blijven in dit ene bestand.

---

## Voorbeeldpagina

`reference/artifact-example.html` in deze map is een volledig werkende pagina
met elk onderdeel hierboven, om de opbouw direct van over te nemen. Eén
kanttekening: het voorbeeld is een los bestand met een volledig
doctype/head/body-skelet, zodat het in een browser opent. Als de omgeving
waarin je publiceert de inhoud in een eigen documentskelet zet (de
Artifact-tool doet dat), neem dan alleen de stijlen en de inhoud van de body
over, nooit de doctype-, html-, head- of body-tags zelf.
