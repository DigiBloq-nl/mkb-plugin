> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen: review-reputation

## Valkuil: een openbaar antwoord plaatsen zonder goedkeuring

**Waarom het telt:** Een antwoord op een review is blijvend, openbaar en staat op
naam van de ondernemer. Elke toekomstige klant die de review vindt, leest het.
"We lossen het de volgende keer op" maakt het niet ongedaan.

### ✗ Fout

Acht antwoorden schrijven, ze allemaal plaatsen en de ondernemer daarna laten zien
wat er uitging.

### ✓ Goed

Toon elk concept naast de review die het beantwoordt en krijg een ja op dat ene
voordat je het plaatst. Eén voor één goedkeuren: een goedkeuring in één keer voor
acht openbare antwoorden is hoe de verkeerde live gaat.

---

## Valkuil: scores van verschillende platforms middelen

**Waarom het telt:** Een 4,3 op Google en een 7,9 op Kiyoh beschrijven verschillende
groepen reviewers, en Kiyoh gebruikt een schaal van 10. Een gemiddelde van de twee
is een getal dat nergens bestaat, en de ondernemer herhaalt het tegen een klant of
zet het op zijn bus.

### ✗ Fout

> Je totale score is 4,2 over 45 reviews.

### ✓ Goed

> Google: 4,3 (34 reviews), vorig kwartaal 4,6.
> Kiyoh: 7,9 (11 zichtbaar). Andere groepen reviewers en een andere schaal; niet gemiddeld.

---

## Valkuil: een gedeeltelijke ophaling van het web als volledig behandelen

**Waarom het telt:** Openbare reviewpagina's pagineren, kappen af en wisselen de
volgorde. Een rapport op basis van de eerste pagina leest als het hele beeld, dus
de ondernemer concludeert dat er geen nieuwe klachten zijn terwijl er op pagina
twee drie staan.

### ✗ Fout

> Kiyoh-reviews: 6

### ✓ Goed

> Kiyoh (web, gedeeltelijk): 6, pagina toont alleen de meest recente

Vraag daarna één keer om een export. Dat kost de ondernemer een paar minuten en
verbetert elke volgende run.

---

## Valkuil: stille klanten alleen op stilte rangschikken

**Waarom het telt:** Een lijst gesorteerd op de langste tussenpoos loopt vol met
jaarklanten die prima tevreden zijn en eenmalige kopers die nooit terug zouden
komen. De ondernemer werkt de bovenkant af, vindt er niets aan en stopt ermee.

### ✗ Fout

Elke klant sorteren op dagen sinds de laatste bestelling en 200 namen overhandigen.

### ✓ Goed

Meet elke klant tegen zijn eigen mediane tussenpoos en rangschik daarna op eerdere
waarde. Vijftien namen die de ondernemer echt belt, zijn beter dan tweehonderd die
hij niet belt. Zet iedereen die een slechte review gaf en daarna stil werd bovenaan,
ongeacht de waarde: ze zeiden wat er mis was en vertrokken toch.

---

## Valkuil: een korting aanbieden waar de ondernemer nooit toestemming voor gaf

**Waarom het telt:** Een terugwinbericht dat 20% korting belooft, is een toezegging
die de ondernemer moet nakomen zodra het binnen is. Het schrijven voordat je het
vraagt, maakt van een probleem met klantverlies een probleem met marge, en de
ondernemer merkt het pas als de klant de korting gebruikt.

### ✗ Fout

> Hoi Dana, we hebben je gemist. Hier is 20% korting op je volgende beurt.

Niemand heeft met 20% ingestemd.

### ✓ Goed

Vraag vóór het schrijven wat er op tafel ligt: een aanbod, een gewoon berichtje of
een telefoontje van de ondernemer. Schrijf alleen binnen dat antwoord, en zeg
eerlijk wanneer een telefoontje beter is dan een kortingscode: een mail aan iemand
die € 9.000 heeft uitgegeven, leest als een mailinglijst.

---

## Valkuil: in het openbaar in discussie gaan met een reviewer

**Waarom het telt:** Het publiek is niet de reviewer. Het is de volgende klant die
de wisseling leest en beoordeelt hoe dit bedrijf zich gedraagt als het wordt
uitgedaagd. Een juiste, goed onderbouwde weerlegging verliest die lezer nog steeds.

### ✗ Fout

> Volgens onze gegevens was de monteur binnen het afgesproken tijdvak aanwezig, en
> onze voorwaarden vermelden duidelijk dat onderdelen 5 tot 7 werkdagen duren.

### ✓ Goed

Corrigeer één feitelijk punt, bied een echte contactroute en stop. Onder de 60
woorden. Overtreedt de review de regels van het platform, leg de ondernemer dan
eerlijk de route naar verwijdering uit, inclusief dat de meeste verzoeken worden
afgewezen, in plaats van te beloven dat hij verdwijnt.

---

## Valkuil: limieten van PayPal bij het opvragen van geschillen

**Waarom het telt:** De API voor geschillen van PayPal remt flink af bij periodes met veel geschillen. Stilletjes opnieuw proberen kost de gebruiker tijd zonder terugkoppeling.

### ✗ Fout
Automatisch 3× opnieuw proberen zonder terugkoppeling. De gebruiker ziet 30 seconden of langer een wachticoon voordat er een fout komt.

### ✓ Goed
Sla PayPal bij de eerste limietfout over, zet `PayPal: afgeremd, niet meegenomen` bij Bronnen en ga door met de andere koppelingen. Vermeld dat de gebruiker het opnieuw kan proberen met een smallere periode.

---

## Valkuil: letterlijke citaten geparafraseerd of samengevat

**Waarom het telt:** De ondernemer moet de echte woorden van de klant zien, niet de interpretatie van Claude. Parafraseren vernietigt de geloofwaardigheid van het rapport.

### ✗ Fout
**Thema: trage levering** (8 signalen)
> Klanten meldden dat bestellingen later binnenkwamen dan verwacht.

### ✓ Goed
**Thema: trage levering** (8 signalen)
> "Twee weken geleden besteld en nog steeds niets, dit is onacceptabel." [Gmail]
> "Pakket was 10 dagen te laat en de klantenservice reageerde nooit." [Zoho Desk]

---

## Valkuil: HubSpot met 0 tickets behandeld als fout

**Waarom het telt:** Testportalen en nieuwe accounts hebben terecht 0 tickets. Een waarschuwing tonen geeft ruis en ondermijnt het vertrouwen.

### ✗ Fout
> ⚠️ HubSpot gaf 0 tickets. Controleer je koppeling of rechten.

### ✓ Goed
Noteer `HubSpot-tickets: 0` bij Bronnen en ga door. Meld alleen een probleem met de koppeling als de authenticatie zelf mislukt.

---

## Valkuil: te smalle lijst trefwoorden voor Gmail

**Waarom het telt:** Klanten gebruiken geen standaard klachtwoorden. Een ervaring van één ster verschijnt vaak als "duurde eeuwen" of "nooit meer", niet als "teleurgesteld".

### ✗ Fout
Alleen zoeken op: `terugbetalen annuleren ontevreden`

### ✓ Goed
Gebruik de volledige beginlijst in `sources.md`, met formuleringen als "duurde eeuwen" en "nooit meer", in het Nederlands en het Engels. Laat het eruit halen van thema's het signaal van de ruis scheiden: te veel meenemen is goedkoper dan een gemist thema.
