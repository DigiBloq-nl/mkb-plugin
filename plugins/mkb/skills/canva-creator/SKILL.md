---
name: canva-creator
description: >
  Neemt een goedgekeurde contentbriefing en voert een campagne van begin tot
  eind uit: bouwt de postplanning, maakt Canva-ontwerpen voor socialmediaberichten,
  schrijft bijschriften en mailteksten en zet socialmediaberichten klaar in
  HubSpot. Canva wordt alleen gebruikt voor socialmediaberichten (Instagram,
  Facebook, X, LinkedIn); mailinhoud wordt als platte tekst geschreven en in de
  chat getoond, zodat de ondernemer hem vanuit zijn eigen mailtool verstuurt.
  Elke stap vraagt een uitdrukkelijke goedkeuring van de ondernemer. Dit is de
  campagne-uitvoerder in één keer: er gaat een afgeronde briefing in en er komt
  een volledige campagne uit. Gebruik dit als de ondernemer een goedgekeurde
  briefing overdraagt of ernaar wijst: "voer deze briefing uit", "zet de
  campagne in gang", "maak berichten van deze briefing", "bouw de campagne uit
  het plan dat we goedkeurden". Voor dagelijks posten zonder briefing ("ik moet
  vaker posten", "wat zullen we posten") gebruik je social-content-engine; die
  beheert de vaste planning.
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Canva-campagnemaker

## Reikwijdte

Deze skill voert een campagne uit in vijf opeenvolgende fasen, elk met een
goedkeuringsmoment van de ondernemer:

```
briefing → planning → beeldinventaris → Canva-ontwerpen → teksten → klaarzetten in HubSpot
```

| Route | Kanalen | Wat deze skill oplevert |
|------|----------|--------------------------|
| Canva (social) | Instagram, Facebook, X, LinkedIn | Canva-ontwerp + bijschrift + ingepland HubSpot-bericht |
| Alleen tekst | Mail (nieuwsbrief, marketingmail, reeks) | Onderwerp + voorvertoningstekst + inhoud, in de chat getoond zodat de ondernemer verstuurt |

**Canva wordt in geen enkel geval gebruikt voor mailregels**: geen sjablonen,
geen automatisch invullen, geen ontwerpkopieën, geen uploads, geen exports.
Mailbeelden vallen buiten deze skill, omdat automatisch invullen van
mailsjablonen opvulbeelden oplevert als er meer beeldvakken zijn dan foto's,
en omdat voorbeeldminiaturen van varianten in de chat niet laden. Vraagt de
ondernemer om een Canva-mailontwerp, zie dan `reference/gotchas.md` voor de
tekst waarmee je hem doorverwijst.

---

## Voorbereiding

Controleer vóór fase 1:

1. **Briefing.** De gebruiker heeft naar een goedgekeurde briefing verwezen of
   haar geplakt. Zo niet: "Ik heb de contentbriefing nodig voordat ik de
   campagne kan bouwen. Heb je er een uit de skill content-strategy, of wil je
   er nu een schrijven?"

2. **Canva-abonnement.** Pro/Teams vraagt dat de gebruiker het sjabloon met
   de hand uit zijn bibliotheek kiest (geen API voor automatisch invullen).
   Enterprise kan automatisch invullen vanuit merksjablonen.

3. **HubSpot-abonnement.** Socialmediaberichten klaarzetten vraagt Marketing
   Hub Professional. Bij Starter of Free sla je fase 5 over en exporteer je
   een CSV (zie [reference/hubspot-staging.md](reference/hubspot-staging.md)).

4. **Merkmateriaal.** Is een webwinkel gekoppeld (Shopify of Wix, gelijkwaardig,
   `../../shared/connector-neutrality.md`), lees dan eerst de productlijst:
   titels, afbeeldings-URL's en prijzen van elk product dat in de briefing staat.
   Alleen lezen: er wordt niets naar Canva geüpload tot fase 2 stap 5, en dan
   alleen de afbeeldingen die de vakken van de goedgekeurde planning nodig hebben.
   Die lijst is de beginvoorraad aan foto's; vraag alleen naar producten waarvan
   de winkel geen afbeelding heeft. De ophaalregels (welke velden, de regel voor
   prijsclaims) staan in
   [../social-content-engine/reference/shopify-assets.md](../social-content-engine/reference/shopify-assets.md)
   (geschreven voor Shopify; productafbeeldingen uit Wix volgen dezelfde stappen
   vanuit de toollijst). Zonder webwinkel controleer je het pad naar
   productfoto's op schijf, of dat de merkset in Canva actief is.

5. **Ontwerpbudget.** Schat het Canva-volume van de campagne en toon het
   voordat fase 1 begint. Standaard zijn er 3 kandidaten per Canva-regel;
   elk ontwerp kost ongeveer 5 API-aanroepen (invullen + export + opvragen).

   ```
   Ontwerpbudget voor deze campagne:
     Canva-regels (social): 8
     Kandidaten per regel:  3   (standaard; zeg "één kandidaat" voor 1)
     Totaal ontwerpen:      24
     API-aanroepen (ca.):   ~120  (invullen + export + opvragen)

   Canva-limiet: 100 verzoeken per minuut. Dit kost ongeveer 2 à 3 minuten
   ontwerpen, ruim binnen de limiet van je abonnement. Doorgaan?
   ```

   Komt het verwachte totaal boven de 30 ontwerpen, adviseer dan vooraf de
   modus met één kandidaat: grote campagnes raken hun ruimte snel kwijt. De
   ondernemer kan de standaard vóór fase 1 op 1, 2 of 3 kandidaten per regel
   zetten. Leg de gekozen waarde vast voor de hele sessie.

---

## Werkwijze

### Fase 1: postplanning

Haal uit de briefing: inhoudelijke thema's, kanalen, ritme, vaste data
(lanceringen, acties, feestdagen).

Bouw een planningstabel met een kolom `Route` die elke regel naar Canva of
naar alleen tekst stuurt:

| Datum | Kanaal | Route | Thema | Soort beeld | Invalshoek bijschrift/onderwerp |
|------|---------|------|-------|------------|-----------------------|
| 02-06 | Instagram-tijdlijn | Canva (social) | Lancering linnen | Vierkant bericht | "eindelijk een jurk die…" |
| 05-06 | Mail | Alleen tekst | Lancering linnen | Mailtekst | "Linnen dat echt ademt" |

Label elke mailregel als `Alleen tekst` voordat je de planning toont. Houd
het bij maximaal 30 dagen, tenzij de briefing iets anders zegt. Meld
planningsconflicten (twee berichten op dezelfde dag over hetzelfde product)
meteen.

**Controlepunt 1.** Toon de planning. Vraag: "Klopt dit met het plan? Data
verschuiven, kanalen toevoegen of thema's omwisselen?" Herhaal tot hij is
goedgekeurd en zeg de verdeling daarna hardop ("N regels gaan via Canva, M
regels via alleen tekst") voordat je verdergaat. Een verkeerde indeling hier
vinden kost niets; haar vinden na het maken van ontwerpen wel.

---

### Fase 2: beeldinventaris (alleen Canva-regels)

Mailregels slaan deze fase helemaal over. Bouw voor elke regel `Canva (social)`
een overzicht van wat het sjabloon nodig heeft en wat er al is.

1. **Noem elk beeldvak bij naam.** Vierkante Instagramberichten hebben meestal
   1 à 2 beeldvakken; carrousels en productrasters kunnen er 5 of meer hebben.
   Noem ze afzonderlijk (`Header_Image`, `Product1_Image`, `Product2_Image`,
   …), nooit samengevat als "productfoto's".
   - Enterprise: lees de veldnamen uit `dataset[].label` van het merksjabloon
     (`GET /v1/brand-templates/{id}`).
   - Pro/Teams: tel elke afzonderlijke beeldrechthoek in het sjabloon.

2. **Inventariseer wat er is.** Tekst uit de briefing (productnamen,
   aanbiedingstekst, slogans, prijzen), product-URL's die bij de voorbereiding
   uit de gekoppelde webwinkel zijn gelezen (geüpload in stap 5, alleen voor de
   vakken die de tabel met ontbrekende onderdelen nodig heeft, en dan vastgelegd
   met hun `asset.id`), productfoto's die al in Canva staan (`GET /v1/assets`)
   of op de schijf van de ondernemer, kleuren en lettertypen van de merkset
   (Enterprise). Een prijs in een bijschrift komt uit de waarde die de webwinkel
   teruggaf of uit de briefing, nooit uit je geheugen.

3. **Bouw de tabel per vak.** Eén regel per vak per ontwerp, niet per ontwerp.

   | Datum | Vaknaam | Soort vak | Beschikbaar | Status |
   |------|-----------|-----------|-----------------|--------|
   | 02-06 | Hero_Image | beeld | bloom_summer.jpg → asset_id volgt | uploaden |
   | 02-06 | Headline | tekst | "Zomerlinnen, eindelijk" | klaar |
   | 09-06 | Product1_Image | beeld | (niets) | **ONTBREEKT** |

4. **Los verschillen tussen vakken en beeld op met de ondernemer.** Heeft het
   sjabloon meer beeldvakken dan de briefing foto's levert, stop dan en vraag:

   ```
   Het sjabloon "Zomercarrousel" heeft 5 beeldvakken. De briefing gaf me 1
   foto (bloom_summer.jpg). Hoe vul ik de andere 4?

     1. Dezelfde foto in alle 5 vakken gebruiken
     2. Je stuurt me nog 4 foto's (bestandspaden)
     3. Een eenvoudiger sjabloon met minder vakken kiezen
   ```

   Geen ontwerpaanroepen tot de ondernemer kiest. Ontwerpen met lege vakken
   geeft ontwerpen vol standaard landschapsplaatjes van Canva.

5. **Upload ontbrekende foto's en leg gecontroleerde asset-ID's vast.** Upload
   via `POST /v1/asset-uploads` en vraag daarna `GET /v1/asset-uploads/{job_id}`
   op tot `status == "success"`. Leg `asset.id` uit het antwoord vast: dat is
   de enige waarde die in een beeldveld voor automatisch invullen werkt. Een
   lege tekst, een URL, een bestandspad of een verouderd ID geeft zonder
   foutmelding het standaard landschapsplaatje van Canva in plaats van de foto.

6. **Laat het overzicht bevestigen.** Toon de ondernemer de volledige tabel per
   vak, met elk vak opgelost en elk beeld-`asset.id` bevestigd. Dit is de
   laatste stop voor de Canva-API-aanroepen.

---

### Fase 3: Canva-ontwerpen maken

Lees vóór elke Canva-API-aanroep de planning opnieuw en laat elke regel vallen
waarvan de `Route` niet `Canva (social)` is. Mailregels gaan niet door deze
fase.

Maak ontwerpen **één planningsregel per keer**, met 3 kandidaten per regel (of
de waarde uit de voorbereiding). Elke regel volgt dezelfde lus: kandidaten
maken → controleren → exporteren → visueel controleren → mislukte opnieuw →
tonen → wachten op de keuze van de ondernemer → volgende regel. Wacht 30
seconden tussen regels. Zo blijft de piek op 3 ontwerpen + 3 exports per
ongeveer 30 seconden, ruim onder de limiet van 100 verzoeken per minuut van
Canva. Werk niet meerdere regels tegelijk af; één regel per keer is de
bescherming die voorkomt dat de ondernemer halverwege de campagne zijn quotum
raakt.

**Opvraagritme.** Vraag de jobstatus elke 3 à 5 seconden op, niet vaker.
Kortere tussenpozen verbruiken quotum zonder dat het sneller klaar is.

**Voorbeeld-URL's: maar één soort is veilig om in te voegen.** Antwoorden op
automatisch invullen geven `design.canva.ai`-miniaturen terug die binnen
minuten verlopen; ze als markdown-afbeelding invoegen geeft kapotte
"Show Image"-plekken. Vaste export-URL's (`export-download.canva.com` of de
MCP-tool `export-design`) verlopen niet. De ingebouwde Cowork-carrousels tonen
het invulresultaat rechtstreeks via de geauthenticeerde sessie van de
koppeling: laat ze zelf laden en voeg ze niet opnieuw in.

#### Lus per regel

1. **Bepaal het sjabloon.** (Eén keer per sessie: hetzelfde sjabloon voor alle
   regels, tenzij de planning verschillende soorten beeld mengt.)
   - Enterprise: `GET /v1/brand-templates`, gefilterd op soort beeld.
   - Pro/Teams: `GET /v1/designs?ownership=any&query={template name}`, toon de
     beste 3 aan de ondernemer en laat er één bevestigen vóór het ontwerpen.

2. **Maak de kandidaten van de regel tegelijk.** Start de 3 kandidaten van de
   regel tegelijk (of N uit de voorbereiding).
   - Enterprise: `POST /v1/autofills` per kandidaat met het sjabloon-ID en de
     veldwaarden. Vraag alle jobs tegelijk op.
   - Pro/Teams: `POST /v1/designs` om kopieën te maken. Beschrijf de tekst- en
     beeldaanpassingen die de ondernemer in Canva doet; verzamel de ontwerp-ID's.

3. **Controleer de jobstatus.** Bevestig per kandidaat dat
   `GET /autofills/{job_id}` `status == "success"` gaf en dat
   `result.design.id` aanwezig is. Behandel fouten per ontwerp:
   - `JOB_FAILED` → lees `job.error.message`, herstel de veldwaarden of
     asset-ID's en probeer het één keer opnieuw.
   - `RATE_LIMIT_EXCEEDED` (eerste keer deze sessie) → wacht 60 seconden en
     probeer die ene kandidaat één keer opnieuw. Dat vangt korte pieken op.
   - `RATE_LIMIT_EXCEEDED` (tweede keer deze sessie) **of** een fout
     `quota_exceeded` of daglimiet → stop direct met ontwerpen. Niet opnieuw
     proberen. Toon de voortgang en vraag:

     ```
     Canva remt de campagne af. Stand tot nu toe:
       ✓ Gemaakt:   Berichten 1 t/m 4 (12 ontwerpen)
       ⏸ Over:      Berichten 5 t/m 8 (12 ontwerpen nog niet gemaakt)

     Hoe gaan we verder?
       1. Overstappen op 1 kandidaat per resterende regel (4 ontwerpen): nu klaar
       2. Campagne pauzeren: over 60 minuten verder als het quotum weer aangevuld is
       3. Stoppen met ontwerpen: verder met wat er is, door naar de bijschriften
     ```

     Wacht op de keuze van de ondernemer. Niet in een lus opnieuw proberen.

4. **Exporteer elke geslaagde kandidaat naar een vaste PNG.** Start de exports
   van de regel tegelijk.
   - REST: `POST /v1/exports` met `format.type: "png"`, vraag
     `GET /v1/exports/{job_id}` op tot het gelukt is, leg `urls[0]` vast.
   - Canva MCP: `export-design` met het ontwerp-ID.

   Deze vaste URL's worden in voorbeelden ingevoegd en later aan het
   HubSpot-bericht gehangen. De miniatuur uit het invulantwoord wordt verderop
   nooit gebruikt.

5. **Controleer elke export met het oog.** Bekijk de afbeelding en keur af als
   je een van deze ziet; ze wijzen allemaal op een leeg vak of verkeerd beeld:
   - Algemeen landschap met wolken en groene heuvels (het standaard
     opvulbeeld van Canva)
   - Effen grijze rechthoeken waar een foto hoort
   - Lorem ipsum of standaardtekst van het sjabloon
   - Een onderwerp dat niet bij de briefing past (verkeerd product, verkeerd merk)

   Valt een kandidaat af: controleer het overzicht voor het betreffende vak,
   herstel het `asset.id`, maak alleen die kandidaat opnieuw, exporteer en
   controleer opnieuw.

6. **Probeer per kandidaat opnieuw bij een gedeeltelijke mislukking.** Mislukte
   1 van de N kandidaten in de regel bij stap 3 of 5, maak dan alleen die
   opnieuw: doe niet de hele regel over en toon geen half kapotte carrousel.
   Mislukt ook de tweede poging:

   ```
   De derde kandidaat voor het bericht van 09-06 blijft mislukken: Canva gaf
   [fout / opvulbeeld]. Hoe gaan we verder?

     1. Overslaan: de andere 2 tonen en door
     2. Voor alleen deze kandidaat een eenvoudiger sjabloon nemen
     3. Nog één keer proberen met een andere foto
   ```

7. **Toon de kandidaten van de regel.** Laat de ingebouwde Cowork-carrousel
   het invulresultaat tonen. Zet er een tekstvraag onder:

   ```
   De kandidaten voor 09-06 staan klaar: blader door de carrousel hierboven.
   Welke gebruik ik voor het bericht van 09-06?
   ```

   Laadt de carrousel niet of is één positie kapot, voeg dan de vaste
   export-PNG-URL's uit stap 4 in. Laatste uitweg: link naar de bewerk-URL
   van het ontwerp in Canva (`https://www.canva.com/d/{design_id}`). Voeg
   nooit opnieuw `design.canva.ai`-URL's in.

8. **Wacht 30 seconden en ga dan naar de volgende regel.**

**Controlepunt 2.** Gehaald zodra de ondernemer per planningsregel één ontwerp
heeft gekozen. Wil hij een nieuwe versie, maak dan alleen die ene kandidaat
opnieuw.

---

### Fase 4: teksten schrijven

Schrijf voor elke planningsregel de tekst. Socialmediaregels krijgen een
bijschrift; mailregels een volledige mail.

**Bijschriften voor social** (Instagram, Facebook, X, LinkedIn):

- Lengte: passend bij het kanaal (Instagram ≤ 2.200 tekens; Facebook ≤ 500
  aanbevolen; X ≤ 280).
- Opbouw: haakje → één voordeel van het product → oproep tot actie → 3 à 5
  hashtags (geen 30).
- Stem: volg de toonaanwijzingen van de briefing. Zegt de briefing "luchtig en
  vriendelijk", schrijf dan geen kantoortaal.
- Geen opvulling. Geen "Spannend nieuws!" of "We zijn trots om aan te
  kondigen". Begin met de waarde.

**Mailinhoud** (Claude schrijft de hele mail; geen Canva):

- Onderwerp: ≤ 50 tekens, specifiek, geen klikaas. "De voorjaarsklussen lopen
  vol" is beter dan "Mis dit niet!"
- Voorvertoningstekst: ≤ 90 tekens, vult het onderwerp aan zonder het te
  herhalen.
- Inhoud: gewone tekst, 100 tot 250 woorden. Openingszin die het lezen
  verdient → 1 à 2 alinea's inhoud → één duidelijke oproep tot actie →
  afsluiting.
- Stem: dezelfde toonaanwijzingen als bij social. Ondernemers willen dat hun
  mails klinken als zijzelf, niet als een sjabloonnieuwsbrief.
- Geen verwijzingen naar beeld. Schrijf niet "zie de afbeelding hierboven".
  Wil de ondernemer beeld, dan voegt hij dat toe in zijn mailtool.
- Eén oproep tot actie per mail. Kies de belangrijkste handeling en begin
  ermee.
- Marketingmail gaat alleen naar mensen die daar toestemming voor gaven of
  bestaande klanten volgens de regels voor direct marketing; dat regelt de
  ondernemer in zijn mailtool. Zet altijd een afmeldmogelijkheid in de
  afsluiting.

Toon bijschriften in de chat onder elke socialmediaregel. Toon volledige
mails in de chat onder elke mailregel:

```
Onderwerp: <onderwerpregel>
Voorvertoning: <voorvertoningstekst>

<inhoud>
```

Uitgewerkte voorbeelden staan in
[reference/examples/boutique-brief-campaign.md](reference/examples/boutique-brief-campaign.md).

**Controlepunt 3.** "Bijschriften of mails die anders moeten? Noem de datum en
wat er moet veranderen." Herhaal tot alles is goedgekeurd.

---

### Fase 5: klaarzetten in HubSpot + mail overdragen

Zet de socialmediaberichten klaar in HubSpot. Mailinhoud wordt niet
klaargezet: die toon je in de chat, zodat de ondernemer haar in zijn mailtool
plakt. De API-velden staan in
[reference/hubspot-staging.md](reference/hubspot-staging.md).

1. **Maak de campagne aan.** `POST /marketing/v3/campaigns` met de
   campagnenaam en de begin- en einddatum uit de planning.

2. **Zet elk socialmediabericht klaar.** `POST` naar de HubSpot Social API per
   regel `Canva (social)`:
   - `channel`: koppel het kanaal uit de planning aan het HubSpot-account-ID
   - `scheduledAt`: ISO 8601-tijdstip; controleer vóór de aanroep dat het in
     de toekomst ligt (tijdzone Europe/Amsterdam, tenzij de ondernemer iets
     anders opgeeft)
   - `content.body`: goedgekeurd bijschrift
   - `attachments`: vaste Canva-export-PNG-URL uit fase 3
   - `status`: `SCHEDULED` (nooit `PUBLISHED`)

3. **Bevestig de wachtrij.** Roep
   `GET /marketing/v3/social/posts?status=SCHEDULED` aan, toon de lijst en geef
   een directe link naar de campagneweergave in HubSpot.

4. **Draag de mailinhoud over.** Toon per mailregel het goedgekeurde onderwerp
   + de voorvertoningstekst + de inhoud in de chat, gegroepeerd per
   verzenddatum. De ondernemer plakt ze in zijn mailtool (HubSpot Marketing
   Email, Gmail, Microsoft 365, of een ander mailprogramma; Mailchimp en
   vergelijkbare diensten via `build-connector` of door te plakken).

**Laatste controlepunt.**

```
Je socialmediaberichten staan ingepland in HubSpot: [link]
Ze gaan op het geplande moment uit; je kunt elk bericht in HubSpot annuleren of aanpassen.

De mailteksten staan hieronder: plak ze in je mailtool als je klaar bent
om te versturen:

  05-06: "De voorjaarsklussen lopen vol"
  15-07: "De onderhoudsmomenten voor de zomer raken vol"

Nog iets aanpassen voordat we klaar zijn?
```

Toon naast die samenvatting (nooit in plaats ervan) de campagne als
HTML-artifact in de huisstijl (`../../shared/artifact-style.md`): de
postplanning als tabel, per regel een statuslabel per kanaal (ingepland /
geschreven / overgedragen), en per regel een paneel met het goedgekeurde
bijschrift of de mailtekst en de link naar de export-PNG.

**Afsluitend aanbod.** Eén regel over wat de campagne nu bevat, daarna de ene
meest relevante volgende stap met de zin waarmee je hem start: meestal "werkt
mijn marketing?" (`growth-pulse`) zodra de berichten uitgaan. Hooguit twee
andere: "maak de content" (`social-content-engine`) voor de vaste planning, of
"mijn advertenties" (`ad-manager`). Maximaal drie; bied nooit opnieuw iets aan
wat de ondernemer in deze sessie heeft afgeslagen.

---

## Goedkeuringsmomenten

- **Geen Canva-aanroepen voor mailregels.** Controleer de kolom `Route` vóór
  elke API-aanroep.
- **Niet publiceren.** Elk HubSpot-bericht wordt klaargezet als `SCHEDULED`; de
  ondernemer bepaalt wanneer het live gaat.
- **Toon het ontwerpbudget altijd bij de voorbereiding.** De ondernemer ziet
  het totale aantal ontwerpen en keurt het goed voordat fase 1 begint.
- **Eén regel per keer in fase 3.** Kandidaten binnen een regel gaan
  tegelijk, maar regels gaan na elkaar met 30 seconden ertussen: dat is de
  bescherming van het quotum.
- **Bij de tweede quotumfout: stoppen en vragen.** Nooit in een lus opnieuw
  proberen.
- **Exporteer altijd naar een vaste PNG voordat je iets toont.** Een geslaagde
  job betekent niet dat het ontwerp goed is opgebouwd.
- **Voeg nooit `design.canva.ai`-URL's in berichten in.** Ze verlopen.
- **Maak nooit de hele regel opnieuw als één kandidaat mislukt.** Alleen per
  kandidaat opnieuw.
- **Kies nooit zelf een sjabloon voor Pro/Teams-gebruikers.** Altijd laten
  bevestigen.
- **Sla de inventaris per vak nooit over.** Sjablonen met meerdere vakken tonen
  opvullandschappen zodra een vak leeg is.
- **Sla controlepunt 1 nooit over.** Ontwerpen voordat de planning is
  goedgekeurd, is de grootste bron van verspild werk in deze skill.

---

## Referentie

- [reference/canva-api.md](reference/canva-api.md): eindpunten van de Canva
  Connect API, uploaden, exportformaten, MCP-tegenhangers
- [reference/hubspot-staging.md](reference/hubspot-staging.md): HubSpot
  Social API en de CSV-uitweg voor abonnementen zonder Professional
- [reference/gotchas.md](reference/gotchas.md): goede en foute patronen bij
  veelvoorkomende fouten
- [reference/examples/boutique-brief-campaign.md](reference/examples/boutique-brief-campaign.md):
  volledig uitgewerkte voorbeelden (social met één vak, sjabloon met meerdere vakken)

## Een tool gebruiken die hier niet staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de ondernemer dat deze werkwijze een tool gebruikt die niet gekoppeld of genoemd is, bied dan `build-connector` aan: dat kijkt eerst in de koppelingenlijst en koppelt anders via Zapier, nooit met zelfgebouwde code tegen een kale API. Bestaat de koppeling eenmaal, dan doet de tool mee zoals elke andere optionele koppeling, onder dezelfde goedkeuringsmomenten.
