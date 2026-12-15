> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen

Veelvoorkomende fouten bij de skill social-content-engine.

---

## Valkuil: de planning opnieuw bouwen in plaats van verlengen

**Waarom het telt:** De planning is het blijvende product: zij is de reden dat
dit een contentaanpak is en geen campagnegenerator. Begint elke run met een lege
planning, dan keurt de ondernemer data opnieuw goed die hij al had goedgekeurd,
en worden berichten die vorige maand waren ingepland ongemerkt verdubbeld of
laten vallen.

### ✗ Fout

```
Ondernemer: "Geef me nog een maand aan berichten."
→ Vanaf nul een nieuwe planning van 30 dagen bouwen.
→ Twee regels botsen met berichten die al in HubSpot ingepland staan.
```

### ✓ Goed

```
Open eerst de bestaande planning en meld daarna:
  Gepubliceerd sinds vorige run: 6 berichten (02-06 t/m 24-06)
  Nog ingepland:                 4 berichten (t/m 06-07)
  Gat vanaf:                     07-07

"Ik verleng vanaf 07-07. Zelfde ritme, drie per week?"
```

---

## Valkuil: een bijschrift schrijven voordat je het stemprofiel hebt gelezen

**Waarom het telt:** Trouw aan de stem is de genoemde drempel om deze skill te
gaan gebruiken. Ondernemers haken niet af omdat de afbeeldingen niet kloppen;
ze haken af omdat het bijschrift klinkt als een merkaccount en niet als zijzelf.
Het gedeelde profiel bestaat zodat een correctie die één keer is gemaakt, in
elke skill geldt.

### ✗ Fout

12 bijschriften schrijven in de algemene toon van de branche, ze tonen, en alle
12 herschrijven nadat de ondernemer zegt "dit klinkt niet als mij".

### ✓ Goed

Lees eerst `../../../shared/voice-profile.md`. Veranker je vóór elk bijschrift
op de dingen die nooit mogen, niet alleen vóór het eerste. Is er geen profiel,
bouw er dan een uit zijn eigen berichten en laat het bevestigen voordat je in
grote aantallen schrijft.

---

## Valkuil: een Shopify-prijs uit je geheugen herhalen

**Waarom het telt:** Een verkeerde prijs in een openbaar bericht is niet
stilletjes te herstellen nadat honderd mensen hem zagen. Prijzen veranderen
tussen sessies en de planning leeft lang, dus een getal uit een eerdere run is
geregeld verouderd.

### ✗ Fout

"De split-airco kostte de vorige keer € 2.400, dat gebruik ik weer."

### ✓ Goed

Lees `variants[].price` opnieuw voor elk bericht waarin een getal staat. Gaf de
koppeling er geen terug, zeg dan dat de prijs niet beschikbaar is en vraag het.
Beweer alleen "van X, nu Y" als `compare_at_price` bestaat en echt hoger is.

---

## Valkuil: ook maar één Canva-ontwerp maken voor een mailregel

**Waarom het telt:** Canva valt helemaal buiten de mailroute. Automatisch
invullen van Canva-mailsjablonen geeft opvulbeelden (stocklandschappen, lege
rechthoeken) in de tegels van een dienstenraster, en miniaturen van varianten
laden niet in de chat. Mails zijn in deze skill alleen tekst, punt. Een
Canva-mailontwerp maken, ook maar één, breekt die regel.

### ✗ Fout

```
Planning heeft 6 socialmediaregels + 2 mailregels.
→ Stap 6 maakt 6 socialmediaontwerpen + 2 mailontwerpen.
→ Mailontwerpen gaan de deur uit met opvultegels.
```

Of een variant daarop: "Ik maak het mailsjabloon even, als visueel
voorbeeld", "Ik vond een mailsjabloon dat zou kunnen werken, wil je het zien?",
"Hier is een Canva-ontwerp voor de mail van 05-06…": allemaal verboden.

### ✓ Goed

```
Stap 2: planning gebouwd met een kolom Route.
  - 6 regels gelabeld Canva (social)
  - 2 regels gelabeld Alleen tekst (geen Canva)
Stap 6: maakt precies 6 Canva-ontwerpen. Mailregels gaan naar geen enkel
        Canva-eindpunt.
Stap 8: schrijft 6 bijschriften + 2 volledige mails (onderwerp +
        voorvertoning + inhoud) als platte tekst.
Stap 9: zet 6 socialmediaberichten klaar. Toont 2 mails in de
        chat, zodat de ondernemer ze in zijn mailtool plakt.
```

Vraagt de ondernemer uitdrukkelijk om een Canva-mailontwerp ("kun je een
Canva-versie maken van de mail van 05-06?"), verwijs dan door: "Deze skill
houdt mails bij alleen tekst, omdat de Canva-mailroute opvulbeelden oplevert.
Wil je een in Canva ontworpen mail, bouw hem dan rechtstreeks in Canva, dan
help ik je hier met de tekst."

---

## Valkuil: ontwerpen zonder budgetplan

**Waarom het telt:** Canva begrenst het API-gebruik op 100 verzoeken per
minuut per token, en elk ontwerp kost ongeveer 5 aanroepen (invullen + export
+ opvragen). Een campagne van 10 regels met 4 kandidaten per regel geeft 40
ontwerpen en ongeveer 200 API-aanroepen, en met parallel werken wordt de som
nog ongunstiger. Zonder budget vooraf raakt de ondernemer halverwege de
campagne zijn quotum, zonder duidelijke uitweg en met vier al gemaakte
berichten die ongebruikt blijven liggen.

### ✗ Fout

```
Planning goedgekeurd → direct 4 kandidaten × 8 regels tegelijk starten
→ ~160 API-aanroepen in 90 seconden → RATE_LIMIT_EXCEEDED bij bericht 5 →
in een lus opnieuw proberen → ondernemer zit vast.
```

### ✓ Goed

```
Stap 4: "8 Canva-regels × 3 kandidaten = 24 ontwerpen, ~120
API-aanroepen. Doorgaan met de standaard van 3 kandidaten per regel?"

Stap 6: de 3 kandidaten van regel 1 gaan tegelijk → 30 s pauze → regel 2 →
30 s pauze → regel 3 → … klaar met ongeveer 12 ontwerpen per minuut, ruim
onder het quotum.

Wordt het quotum toch geraakt: stop, toon de voortgang en vraag de
ondernemer of hij naar één kandidaat wil, een uur wil pauzeren of met wat
klaar is door wil naar de bijschriften.
```

---

## Valkuil: controlepunt 1 (planning goedkeuren) overslaan vóór het maken van beeld

**Waarom het telt:** 10 of meer Canva-ontwerpen maken kost API-aanroepen, tijd
en aandacht van de gebruiker. Staan er in de planning verkeerde data of
kanalen, of bedenkt de ondernemer zich over een thema, dan is al dat werk
weggegooid. Het planningscontrolepunt is de goedkoopste plek om een
misverstand te vinden.

### ✗ Fout

Briefing ontvangen → direct `POST /autofills` aanroepen voor alle 12
berichten → ontwerpen tonen voordat de ondernemer het eens is met de planning.

Ondernemer: "O wacht, ik wilde geen berichten in de week van de 15e, dan ben ik weg."

### ✓ Goed

Toon eerst de planningstabel. Wacht op een uitdrukkelijk "ziet er goed uit"
voordat je ook maar één Canva-API-aanroep doet.

---

## Valkuil: het sjabloon heeft meer beeldvakken dan de briefing foto's levert

**Waarom het telt:** Socialmediasjablonen met meerdere afbeeldingen
(Instagram-carrousels, productrasters) kunnen 3 of meer beeldvakken hebben.
Geeft de briefing 1 foto en vraagt het sjabloon er 3, dan tonen de lege vakken
zonder foutmelding het standaard landschapsplaatje van Canva: algemene wolken
en groene heuvels waar productfoto's horen. Het ontwerp lijkt "af" tot de
ondernemer het opent.

(Let op: mailregels slaan Canva in deze skill helemaal over; zie SKILL.md
stap 2. Deze valkuil geldt alleen voor socialmediasjablonen met meerdere
beeldvakken.)

### ✗ Fout

Overzicht bouwen met één regel per ontwerp ("Carrousel: heeft Hero_Image
nodig"). De ene foto uploaden. Ontwerpen. De carrousel gaat de deur uit met
dia 1 gevuld en dia 2 en 3 met hetzelfde algemene landschap.

### ✓ Goed

Bouw het overzicht per vak. Benoem het tekort uitdrukkelijk:

```
Het sjabloon "Carrousel 3 producten" heeft 3 beeldvakken. De briefing gaf
me 1 foto. Hoe vul ik de andere 2?

1. Dezelfde foto in alle 3 vakken gebruiken
2. Ik stuur je nog 2 foto's
3. Een sjabloon met één afbeelding kiezen
```

Wacht op de keuze van de ondernemer voordat je ontwerpt. Laat geen
opvulbeelden de deur uit gaan.

---

## Valkuil: `status: success` vertrouwen zonder te exporteren en te kijken

**Waarom het telt:** Een geslaagde invuljob betekent dat Canva het verzoek
accepteerde en een ontwerp maakte, niet dat het ontwerp de juiste afbeeldingen
bevat. Was een `asset_id` leeg, verouderd of van het verkeerde type, dan geeft
de job nog steeds `status: success` en wordt het ontwerp opgebouwd met
standaard opvulbeelden. De enige manier om het te weten is naar het resultaat
te kijken.

### ✗ Fout

```
Jobstatus: success ✓
result.design.id: aanwezig ✓
→ Tonen aan ondernemer
```

Gevolg: de ondernemer opent de carrousel en ziet stocklandschappen in 3 van
de 4 ontwerpen.

### ✓ Goed

Exporteer na een geslaagde job elk ontwerp naar een vaste PNG via
`POST /exports` (of de MCP-tool `export-design`). Bekijk elke PNG en bevestig
dat er echt beeld in staat: niet het standaard landschap van Canva, geen grijze
rechthoeken, geen lorem ipsum. Toon het pas aan de ondernemer als de visuele
controle geslaagd is.

---

## Valkuil: één ontwerp in een reeks laadt niet

**Waarom het telt:** Mislukt 1 van de 4 ontwerpen in een reeks (jobfout,
verlopen voorbeeld-URL, opvulbeeld) en toon je de halve carrousel toch, dan
ziet de ondernemer drie echte ontwerpen en één grijze "Show Image"-rechthoek.
Hij verliest vertrouwen in de rest van de carrousel, ook al is die in orde.

### ✗ Fout

```
De ontwerpen voor week 1 staan klaar:
[Optie A: echt voorbeeld]
[Optie B: echt voorbeeld]
[Optie C: echt voorbeeld]
[Optie D: Show Image-plek]
Welke gebruik ik?
```

### ✓ Goed

Zie je bij de controle in stap 6 het kapotte ontwerp, maak dan alleen dat
ontwerp opnieuw met het juiste asset_id. Opnieuw exporteren, opnieuw
controleren. Toon pas als alle vier de ontwerpen in de reeks vaste,
gecontroleerde voorbeelden hebben. Mislukt ook de tweede poging, vraag de
ondernemer dan of hij wil overslaan, een ander sjabloon wil of een andere foto
wil proberen.

---

## Valkuil: beeld maken zonder te controleren of alle invulvelden een waarde hebben

**Waarom het telt:** Automatisch invullen in Canva toont zonder foutmelding
lege plekken als een veldwaarde ontbreekt of het genoemde `asset_id` niet
bestaat. Het resultaat is een professioneel ogend sjabloon met lege witte
rechthoeken waar de productfoto en de kop horen.

### ✗ Fout

Planning bouwen → direct alle `POST /autofills` tegelijk starten → de helft
van de ontwerpen komt terug met lege beeldvakken, omdat de productfoto's niet
eerst waren geüpload.

### ✓ Goed

Planning bouwen → elk invulveld per vak inventariseren → ontbrekende
productfoto's uploaden → alle veldwaarden met de ondernemer bevestigen → dan
pas tegelijk ontwerpen, met elk veld vooraf gevuld.

---

## Valkuil: ongeldige waarden doorgeven aan beeldvelden bij automatisch invullen

**Waarom het telt:** Krijgt een beeldveld een lege tekst, een bestandspad, een
URL of een verouderd of ongeldig `asset_id`, dan geeft Canva geen fout maar
toont het zonder melding het standaard opvulbeeld van het sjabloon (bijvoorbeeld
een algemeen landschap met wolken en heuvels). Het ontwerp lijkt "af", maar de
hoofdafbeelding is stockbeeld in plaats van de productfoto van de ondernemer.

### ✗ Fout

Productfoto uploaden → niet wachten tot de uploadjob klaar is → het `job_id`
(niet het `asset.id`) in de invulgegevens zetten → het ontwerp toont een
opvullandschap in plaats van de productfoto.

### ✓ Goed

Productfoto uploaden via `POST /v1/asset-uploads` → `GET /v1/asset-uploads/{job_id}`
opvragen tot `status == "success"` → `asset.id` uit het antwoord halen → precies
dat ID in het beeldveld zetten. Controleer vóór `POST /autofills` dat elk
beeldveld een bevestigd `asset.id` heeft.

---

## Valkuil: Canva-CDN-miniatuur-URL's in markdown invoegen

**Waarom het telt:** Het invulantwoord van Canva geeft kortlevende,
geauthenticeerde CDN-URL's van `design.canva.ai`. Die verlopen binnen minuten.
Voegt Claude ze in als markdown-afbeelding (`![](design.canva.ai/...)`), dan
zijn het kapotte "Show Image"-plekken tegen de tijd dat het bericht getoond
wordt.

### ✗ Fout

8 ontwerpen maken → elke CDN-miniatuur-URL met de hand in het antwoord zetten
als `![Hero 1](https://design.canva.ai/xxx)` → alle afbeeldingen zijn kapotte
grijze plekken, omdat de URL's verliepen voordat ze werden getoond.

### ✓ Goed

Laat de ingebouwde Cowork-carrousel het toolresultaat zelf tonen, of
exporteer elk ontwerp via `POST /exports` en voeg de **vaste** export-URL in.
Laatste uitweg: link naar de vaste bewerk-URL van het ontwerp
(`https://www.canva.com/d/{design_id}`). Voeg nooit opnieuw
`design.canva.ai`-URL's in.

---

## Valkuil: ontwerpen één voor één als losse afbeeldingsblokken tonen

**Waarom het telt:** Zet Claude elk ontwerp in een apart blok
("Hero 1 / [afbeelding] / Hero 2 / [afbeelding]"), dan worden de afbeeldingen
kapotte grijze "Show Image"-plekken. Alle ontwerpen samen in één gegroepeerde
reeks tonen activeert de carrousel van Cowork, die wel goed laadt.

### ✗ Fout

```
Hero 1: portfolio met meerdere panden
[Show Image]
Bekijk in Canva: https://canva.com/d/xxx

Hero 2: casus kustmarkt
[Show Image]
Bekijk in Canva: https://canva.com/d/yyy
```

### ✓ Goed

Toon alle ontwerpen in één gegroepeerd antwoord, zodat ze als carrousel naast
elkaar verschijnen. Zet onder de carrousel één vraag:

```
Hier zijn 4 hoofdontwerpen voor week 1. Blader door de carrousel
hierboven en laat me weten welke je houdt.
```

---

## Valkuil: ontwerpen na elkaar maken in plaats van tegelijk

**Waarom het telt:** Ontwerpen één voor één maken betekent dat de ondernemer N
rondes wacht in plaats van één. Start alle ontwerpverzoeken binnen een reeks
tegelijk en toon de keuze als alle jobs klaar zijn.

### ✗ Fout

Ontwerp 1 maken → wachten → tonen → ontwerp 2 maken → wachten → tonen →
… × 8 ontwerpen. De ondernemer kijkt 10 minuten naar een langzaam druppelende kraan.

### ✓ Goed

Start alle ontwerpen in de huidige reeks tegelijk → vraag alle jobs tegelijk
op → exporteer ze als alles klaar is → controleer met het oog → toon dan pas.

---

## Valkuil: zelf een merksjabloon kiezen voor Pro/Teams-gebruikers

**Waarom het telt:** Pro/Teams-gebruikers hebben geen API-toegang tot
merksjablonen. Raadt Claude een sjabloon op naam en ontwerpt hij met het
verkeerde, dan krijgt de ondernemer ontwerpen in de verkeerde kleuren en
lettertypen en moet hij het werk met de hand in Canva overdoen.

### ✗ Fout

```
Sjabloon "Square Post - Blue" gevonden. Ik gebruik dit voor alle tijdlijnberichten.
```
…gevolgd door 8 blauwe ontwerpen terwijl het merk groen is.

### ✓ Goed

```
Ik vond 3 sjablonen in je Canva-bibliotheek die voor tijdlijnberichten kunnen werken:
1. Square Post - Blue  (laatst bewerkt maart 2026)
2. Summer Promo - Green  (laatst bewerkt april 2026)
3. Product Feature Card  (laatst bewerkt januari 2026)

Welke gebruik ik?
```

---

## Valkuil: de stem van bijschriften verschuift over een lange planning

**Waarom het telt:** Schrijf je 12 tot 20 bijschriften in één keer, dan
verschuift de toon vaak: de eerste volgen de toonaanwijzingen van de briefing,
latere glijden af naar algemene marketingtaal. Ondernemers zien dat meteen.

### ✗ Fout

Bericht 1: "Onze handgemaakte kaarsen zijn het perfecte zomercadeau 🌿" (past bij de briefing: "warm, als een gesprek")  
Bericht 10: "Til je sfeer naar een hoger niveau met onze ambachtelijke geurcollectie." (afgegleden naar kantoortaal)

### ✓ Goed

Veranker je vóór het schrijven op 2 à 3 toonaanwijzingen uit de briefing
(bijvoorbeeld "luchtig, vriendelijk, met een beetje humor"). Lees het eerste
bijschrift opnieuw voordat je een nieuw schrijft. Wijst de ondernemer bij een
bijschrift op een toon die niet klopt, lees dat bijschrift dan opnieuw en
gebruik het als ijkpunt voor de rest.

---

## Valkuil: HubSpot-berichten klaarzetten zonder te controleren of `scheduledAt` in de toekomst ligt

**Waarom het telt:** HubSpot weigert berichten met een `scheduledAt` in het
verleden met een validatiefout. Is de planning op een eerdere datum gebouwd en
zet de ondernemer pas nu klaar, dan kunnen sommige data al voorbij zijn.

### ✗ Fout

Planning op 1 april gebouwd voor berichten in juni → ondernemer keurt op 15 mei
goed → klaarzetten zonder controle → bericht voor "30 april 10:00" geeft 400.

### ✓ Goed

Vergelijk vóór `POST /social/posts` elk `scheduledAt` met de huidige UTC-tijd.
Is een datum voorbij, meld het dan: "Het bericht voor 30 april is al voorbij.
Zal ik het overslaan of naar volgende week verplaatsen?"
