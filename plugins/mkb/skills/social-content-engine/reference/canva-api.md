> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Naslag Canva Connect API

Basis-URL: `https://api.canva.com/rest/v1`  
Authenticatie: Bearer-token (OAuth 2.0). Benodigde scopes: `design:content:read`, `design:content:write`, `asset:read`, `asset:write`, `brandtemplate:content:read` (alleen Enterprise).

---

## Inhoud

1. [Vereisten per abonnement](#vereisten-per-abonnement)
2. [Merksjablonen (Enterprise)](#merksjablonen-enterprise)
3. [Automatisch invullen (Enterprise)](#automatisch-invullen-enterprise)
4. [Ontwerp kopiëren (Pro/Teams)](#ontwerp-kopiëren-proteams)
5. [Beeld uploaden](#beeld-uploaden)
6. [Exporteren](#exporteren)
7. [Foutcodes](#foutcodes)

---

## Vereisten per abonnement

| Functie | Free | Pro | Teams | Enterprise |
|---------|------|-----|-------|------------|
| Ontwerpen maken | ✓ | ✓ | ✓ | ✓ |
| Eigen ontwerpen opvragen | ✓ | ✓ | ✓ | ✓ |
| Merksjablonen (lezen) | nee | nee | nee | ✓ |
| Merksjablonen automatisch invullen | nee | nee | nee | ✓ |
| Beeld uploaden (merkset) | nee | nee | nee | ✓ |
| Beeld uploaden (gebruiker) | nee | ✓ | ✓ | ✓ |

Canva past abonnementen en functies soms aan; controleer bij twijfel wat het account van de ondernemer werkelijk toestaat.

---

## Merksjablonen (Enterprise)

**Merksjablonen opvragen:**
```
GET /brand-templates?query={keyword}&ownership=organization
```
Relevante velden in het antwoord:
- `id`: geef dit door aan het automatisch invullen
- `title`: leesbare naam
- `thumbnail.url`: voorbeeldafbeelding
- `dataset[].label`: namen van de invulvelden (bijvoorbeeld "Headline", "ProductName")

Filter op een `title` die het trefwoord voor de soort beeld bevat (bijvoorbeeld "square post", "story", "email header", of de Nederlandse naam die de ondernemer gebruikt).

---

## Automatisch invullen (Enterprise)

Vult de variabele velden van een merksjabloon en maakt een nieuw ontwerp:

```
POST /autofills
{
  "brand_template_id": "<template_id>",
  "title": "Zomeractie: bericht 1",
  "data": {
    "Headline": { "type": "text", "text": "Zomeractie: 30% korting op kaarsen" },
    "ProductImage": { "type": "image", "asset_id": "<uploaded_asset_id>" }
  }
}
```

Antwoord: `{ "job": { "id": "<job_id>", "status": "queued" } }`

Vraag `GET /autofills/{job_id}` op tot `status == "success"`. Het antwoord
bevat `result.design.id`; gebruik dat voor de export.

---

## Ontwerp kopiëren (Pro/Teams)

Er is voor Pro/Teams-gebruikers geen direct eindpunt "sjabloon kopiëren". Werkwijze:

1. `GET /designs?ownership=any&query={template name}`: ontwerpen op naam opvragen
2. Toon de beste 3 aan de gebruiker; laat er één bevestigen
3. `POST /designs` met `asset_type` om een leeg ontwerp van de juiste
   afmetingen te maken, en beschrijf daarna wat de gebruiker met de hand in Canva moet aanpassen.

Beeld maken bij Pro/Teams is half handwerk: Claude maakt het ontwerp aan en
vult wat de API toestaat; de gebruiker doet de merkspecifieke aanpassingen in Canva
en geeft het ontwerp-ID terug voor de export.

---

## Beeld uploaden

Gebruik dit als de briefing verwijst naar productfoto's op het bureaublad of
in het bestandssysteem van de gebruiker.

**Stap 1: upload starten:**
```
POST /asset-uploads
{ "name_base64": "<base64(filename)>", "types": ["image/jpeg"] }
```
Antwoord: `{ "job": { "id": "<job_id>" }, "upload_url": "<presigned_s3_url>" }` 

**Stap 2: bestand uploaden:**
```
PUT <upload_url>
Content-Type: image/jpeg
Body: <raw file bytes>
```

**Stap 3: opvragen tot het klaar is:**
`GET /asset-uploads/{job_id}` → wacht op `status == "success"` → leg `asset.id` vast.

Maximale bestandsgrootte: 100 MB. Ondersteunde typen: `image/jpeg`, `image/png`, `image/webp`.

---

## Exporteren

**Waarom elk ontwerp exporteren:** de miniatuur uit het invulantwoord op
`design.canva.ai/...` is een kortlevende, geauthenticeerde CDN-URL: hij verloopt
binnen minuten en wordt een kapotte "Show Image"-plek als hij na het verlopen
als markdown-afbeelding is ingevoegd. De uitvoer van `POST /exports` is een
**vaste URL** die veilig is om in voorbeelden in de chat te tonen, aan
HubSpot-berichten te hangen en met de ondernemer te delen.

Exporteer elk ontwerp altijd na het maken, voordat je voorbeelden toont.

```
POST /exports
{
  "design_id": "<design_id>",
  "format": {
    "type": "png",
    "export_quality": "regular",
    "pages": [1]
  }
}
```

Vraag `GET /exports/{job_id}` op tot `status == "success"`. Het antwoord bevat
`urls[]`; gebruik `urls[0]` als voorbeeldlink en als bijlage-URL voor HubSpot.

**Canva MCP-tegenhangers** (als je de Canva-koppeling van Cowork gebruikt in
plaats van rechtstreeks REST):

| Nodig | MCP-tool | Geeft terug |
|------|---------|---------|
| Vaste voorbeeld-URL | `export-design` | Vaste download-URL (veilig om in te voegen) |
| Miniatuur per pagina (stabieler dan het invulantwoord, niet vast) | `get-design-thumbnail` | URL van de paginaminiatuur |
| Alleen ontwerpgegevens | `get-design` | Titel, eigenaar, aantal pagina's, miniatuur |
| Uploaden vanaf de computer van de ondernemer | `upload-asset-from-url` | `asset_id` (één URL per aanroep) |

**Formaat per kanaal:**

| Kanaal | Type | Afmetingen |
|---------|------|-----------|
| Instagram-tijdlijn | `png` | 1080×1080 (vierkant) |
| Instagram-story / Reels-omslag | `png` | 1080×1920 |
| Facebook-tijdlijn | `png` | 1200×630 |
| Kopafbeelding mail | `png` | 600×200 |

---

## Limieten en ontwerpbudget

**Harde limiet:** 100 verzoeken per minuut per token.

**Kosten per ontwerp:** ongeveer 5 API-aanroepen: 1 `POST /autofills` + 1 `POST /exports`
+ ongeveer 3 opvraagrondes (`GET /autofills/{job_id}`, `GET /exports/{job_id}`).
Vraag elke 3 à 5 seconden op; sneller opvragen verbruikt quotum zonder dat het
sneller klaar is.

**Veilig plafond:** ongeveer 15 à 20 ontwerpen per minuut laat ruim marge
onder de limiet van 100 verzoeken per minuut.

**Aanbevolen tempo (gebruikt in fase 3):**

```
3 kandidaten per regel × 1 regel per keer × 30 s tussen regels
= 6 ontwerpen (~30 API-aanroepen) per 30 seconden
= 12 ontwerpen per minuut, ongeveer de helft van het plafond
```

**Formule voor het budget bij de voorbereiding:**

```
totaal_ontwerpen = (regels via Canva) × (kandidaten per regel, standaard 3)
totaal_api_aanroepen ≈ totaal_ontwerpen × 5
ontwerptijd ≈ (totaal_ontwerpen / 12) minuten
```

**Terugschakelen bij `RATE_LIMIT_EXCEEDED`:**

1. Eerste keer in een sessie → wacht 60 s en probeer die ene kandidaat opnieuw.
   Behandel de fout als een korte piek.
2. Tweede keer in dezelfde sessie, of een fout `quota_exceeded` of daglimiet →
   stop met ontwerpen en toon de voortgang aan de ondernemer. Niet opnieuw
   proberen. De skill vraagt de ondernemer of hij (a) terug wil naar 1 kandidaat
   per resterende regel, (b) wil pauzeren en over 60 minuten verder wil, of (c)
   wil stoppen en met wat er al is door wil naar de bijschriften.

---

## Foutcodes

| Code | Betekenis | Wat te doen |
|------|---------|-----------|
| `PERMISSION_DENIED` | Scope ontbreekt of verkeerd abonnement | Controleer het abonnement; vraag de gebruiker Canva opnieuw te koppelen met de juiste scopes |
| `DESIGN_NOT_FOUND` | Verkeerd ontwerp-ID | Vraag de ontwerpen opnieuw op en bevestig het ID |
| `AUTOFILL_FIELD_NOT_FOUND` | Veldnaam in sjabloon klopt niet | Roep `GET /brand-templates/{id}` aan en lees `dataset[].label` opnieuw |
| `RATE_LIMIT_EXCEEDED` | Te veel verzoeken | Eerste keer: wacht 60 s, probeer één keer opnieuw. Tweede keer: stop en vraag de ondernemer (zie Limieten hierboven) |
| `JOB_FAILED` | Asynchrone job mislukt | Bekijk `job.error.message`; vaak is het beeldbestand te groot |
