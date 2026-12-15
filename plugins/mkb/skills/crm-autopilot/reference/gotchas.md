> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen

Randgevallen waarin de skill `crm-autopilot` de grootste kans heeft om slechte CRM-gegevens te maken. Elk punt gebruikt het patroon Goed / Slecht. Voorbeelden zijn fictief.

---

## Valkuil: een dubbel contact aanmaken terwijl het mailadres al in HubSpot staat met andere hoofdletters

**Waarom het telt:** HubSpot ontdubbelt op een exact gelijk mailadres. `Sanne.Visser@lindeboom.example` en `sanne.visser@lindeboom.example` worden als verschillend gezien, en een ondernemer die er al een had aangemaakt, ziet stilletjes een dubbel record verschijnen. Dat kost zijn vertrouwen in de skill.

### ✗ Slecht

> HubSpot doorzocht op `Sanne.Visser@lindeboom.example`: geen overeenkomst. Nieuw contact aanmaken: Sanne Visser (Sanne.Visser@lindeboom.example).

Er wordt een nieuw contact aangemaakt; het bestaande contact `sanne.visser@lindeboom.example` heeft nu een dubbel.

### ✓ Goed

> HubSpot doorzocht op `sanne.visser@lindeboom.example` (hoofdletterongevoelig): geen overeenkomst. Nieuw contact aanmaken: Sanne Visser (sanne.visser@lindeboom.example). Aangekondigd voor het schrijven.

Zet het mailadres altijd om naar kleine letters voordat je zoekt. Kondig het aanmaken aan, zodat de ondernemer missers kan opvangen.

---

## Valkuil: de volledige mailthread als tekst van de activiteit schrijven

**Waarom het telt:** activiteiten in HubSpot zijn om snel te scannen, geen archief van verslagen. Een thread van 12 berichten in de tekst van de activiteit is nutteloos; een samenvatting van drie zinnen over wat er is afgesproken, is bruikbaar.

### ✗ Slecht

> **Tekst van de activiteit:**
> *Van: Sanne Visser, do 09-04…*
> *Hoi! Naar aanleiding van ons gesprek hierbij de specificaties die we bespraken…*
> *[nog 1.200 woorden]*

De ondernemer scrollt er elke keer langs.

### ✓ Goed

> **Tekst van de activiteit:** Sanne bevestigde de omvang van de uitbreiding in Q2: 50 licenties, jaarwaarde € 18.000, startdatum 1 juni. Ze stuurt de getekende opdrachtbevestiging uiterlijk vrijdag. Geen open vragen.

De samenvatting noemt de beslissingen, de getallen en de volgende stap.

---

## Valkuil: automatisch een deal aanmaken als de juiste niet te vinden is

**Waarom het telt:** dubbele deals zijn in HubSpot heel lastig te ontwarren: ze splitsen de activiteitsgeschiedenis, verwarren rapportages, en de ondernemer merkt het meestal weken later als een prognose niet klopt.

### ✗ Slecht

> Geen open deal gevonden voor Sanne Visser bij Lindeboom. Nieuwe deal aanmaken: "Lindeboom, nieuwe kans" en het gesprek daaraan koppelen.

Nu zijn er twee deals voor Lindeboom en de ondernemer heeft geen idee welke de echte is.

### ✓ Goed

> Geen open deal gevonden voor Sanne Visser bij Lindeboom. Bij welke deal zal ik dit vastleggen? Opties: (1) Lindeboom uitbreiding Q2 (gewonnen in februari), (2) Lindeboom verlenging 2027 (open). Of wil je het vastleggen nu overslaan?

Vraag het. Maak nooit een deal aan namens de ondernemer.

---

## Valkuil: zoeken in een lege portal

**Waarom het telt:** een gloednieuwe HubSpot-portal geeft nul contacten en nul deals terug, en elke zoekstap "faalt" dan op een manier die leest als een gegevensprobleem. De skill begint contacten voor te stellen om aan te maken en deals om bij vast te leggen, en de ondernemer eindigt met een CRM dat gevuld is door een vastlegronde in plaats van door zijn eigen inrichting.

### ✗ Slecht

> Geen contact gevonden voor sanne@lindeboom.example. Contact aanmaken. Geen open deal gevonden: bij welke deal zal ik dit vastleggen? (geen opties)

De portal is leeg. Er is geen deal om te kiezen.

### ✓ Goed

> Je CRM heeft nog geen contacten of deals; het lijkt gloednieuw. Ik kan dit gespreksverslag in het spreadsheet-CRM bijhouden tot het gevuld is (bij HubSpot kan ik ook de eigen inrichting starten). Wat wil je?

Controleer eerst de tellingen (stap 3). Een lege portal is een inrichtingsvraag, geen zoekprobleem. Gebruik de vlag `onboarded` van `get_user_details` niet als toets: een portal vol contacten kan nog steeds `onboarded: false` melden. De vlag zegt of de begeleide inrichting van HubSpot is doorlopen, niet of er gegevens zijn.

---

## Valkuil: een wijziging van de dealfase voorstellen op basis van woorden in een mail

**Waarom het telt:** "we gaan ermee verder" in een mail betekent niet altijd "naar gewonnen". Klanten zeggen het ook als ze verdergaan met de evaluatie of met een inkoopstap. Ondernemers hebben context die de skill niet heeft. Automatisch de fase verhogen beschadigt de pijplijn.

### ✗ Slecht

> Mail van Sanne zegt "we gaan ermee verder". Voorstel `dealstage` → Closed Won. Wordt nu geschreven.

### ✓ Goed

> Ter info: de mail van Sanne van 18-04 ("we gaan verder met de evaluatie van jullie voorstel") kan op een fasewijziging wijzen. Huidige fase is "Offerte verstuurd". Wil je hem verhogen? Ik wijzig de fase niet zonder jouw uitdrukkelijke ja.

Laat het bewijs zien, houd het schrijven tegen.

---

## Valkuil: een volgende stap van de ondernemer overschrijven bij opschonen

**Waarom het telt:** de ondernemer heeft misschien een volgende stap ingesteld op basis van context die de skill niet ziet: een telefoontje, een Slack-thread, een eigen notitie. Die overschrijven omdat een recente mail iets anders suggereert, wist echt werk.

### ✗ Slecht

> `hs_next_step` zegt nu "wachten op juridische check". Laatste mail van Sanne zegt "laten we de prijsbespreking inplannen". `hs_next_step` wordt bijgewerkt naar "prijsbespreking inplannen".

### ✓ Goed

> `hs_next_step` zegt nu "wachten op juridische check" (3 dagen geleden door jou ingesteld). De mail van Sanne van 19-04 wijst erop dat er ook een prijsbespreking nodig is. Toevoegen of vervangen? Huidig → voorstel: "wachten op juridische check" → "wachten op juridische check; daarna prijsbespreking inplannen". Akkoord?

Toon de huidige waarde, stel de wijziging uitdrukkelijk voor, wacht op goedkeuring.
