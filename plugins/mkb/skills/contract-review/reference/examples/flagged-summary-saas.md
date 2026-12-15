> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Voorbeeld: samenvatting op ernst van een SaaS-leverancierscontract

Een uitgewerkt voorbeeld van de uitvoer van contract-review. Contract: een
SaaS-abonnement van een middelgrote softwareleverancier. Alle namen en bedragen
zijn verzonnen.

---

## Invoer

> "Kijk deze SaaS-overeenkomst na voordat ik teken. We zijn een adviesbureau met 12 mensen."

Contract: SaaS-abonnementsovereenkomst van 18 pagina's, standaardcontract van
de leverancier, toepasselijk recht: Iers recht.

---

## Uitvoer

### 📋 Samenvatting van het contract

Abonnement van 12 maanden, jaarlijks stilzwijgend verlengd. De leverancier
levert software voor projectbeheer. Je betaalt € 2.400 per jaar, maandelijks
gefactureerd. De leverancier host de gegevens; de gegevens blijven van jou,
maar je geeft de leverancier een ruime licentie om ze te gebruiken voor
"productverbetering". Je kunt opzeggen met een termijn van 30 dagen, maar
betaalt dan door tot het einde van de looptijd.

---

### 🔴 Rode vlaggen (eerst tegenin gaan, dan tekenen)

**1. Aansprakelijkheidsplafond veel te laag**

> *"IN NO EVENT SHALL VENDOR'S LIABILITY EXCEED THE AMOUNTS ACTUALLY PAID BY CUSTOMER IN THE THREE (3) MONTHS PRECEDING THE CLAIM."*

**Probleem:** drie maanden abonnement is € 600. Lekt de leverancier de
gegevens van je klanten, dan krijg je hooguit € 600 terug, wat de schade ook
is. Voor een adviesbureau dat klantgegevens verwerkt is dat te weinig.

**Vraag om:** een plafond van 12 maanden abonnement (€ 2.400), of een vast
minimum voor beveiligingsincidenten. Voorgestelde tekst:

> *"Vendor's total liability shall not exceed the greater of (a) fees paid in the twelve (12) months preceding the claim or (b) EUR [bedrag invullen] for claims arising from data security incidents."*

Het bedrag in (b) kies je samen met je jurist en je verzekeraar; het staat hier
bewust open.

---

**2. Stilzwijgende verlenging met een opzegvenster van 60 dagen**

> *"This Agreement shall automatically renew for successive one-year terms unless either party provides written notice of non-renewal no less than sixty (60) days prior to the end of the then-current term."*

**Probleem:** je moet uiterlijk 60 dagen voor het einde opzeggen. Mis je dat,
dan zit je weer een jaar vast. Bij een contract van € 2.400 per jaar raak je
die datum makkelijk uit het oog.

**Vraag om:** een opzegtermijn van 30 dagen, of een herinneringsplicht voor de
leverancier. Zet in elk geval de opzegdatum nu in je agenda (teken je op
01-05-2026, dan is dat uiterlijk 02-03-2027).

---

### 🟡 Gele vlaggen (onderhandelen als het kan)

**3. Ruime licentie op je gegevens**

> *"Customer grants Vendor a non-exclusive, worldwide license to use, process, and analyze Customer Data to improve Vendor's products and services."*

**Zorg:** de leverancier mag je gegevens gebruiken, ook projectgegevens van
je klanten, om het eigen product te verbeteren. Dat kan botsen met je
geheimhoudingsafspraken met klanten. Zitten er persoonsgegevens in, dan hoort
er onder de AVG ook een verwerkersovereenkomst bij; die ontbreekt in dit
pakket.

**Vraag om:** alleen gebruik van samengevoegde, geanonimiseerde gegevens, en
een verwerkersovereenkomst. Voorgestelde tekst:

> *"...limited to aggregated, de-identified data and expressly excluding any Customer Data that identifies Customer's clients or projects."*

---

**4. Geen hersteltermijn bij ontbinding**

> *"Vendor may terminate this Agreement immediately upon Customer's material breach."*

**Zorg:** de leverancier kan je toegang meteen afsluiten bij elke "material
breach", zonder kans om het te herstellen. Wat "material" is, staat er niet.
Je kunt midden in een project je gegevens kwijt zijn.

**Vraag om:** een hersteltermijn van 15 dagen na schriftelijke
ingebrekestelling. Voorstel: *"...upon written notice and Customer's failure to cure such breach within fifteen (15) days."*

---

**5. Buitenlands recht en buitenlandse rechter**

> *"This Agreement shall be governed by the laws of Ireland."*

**Zorg:** een geschil voer je dan naar Iers recht, met hogere kosten en een
taal- en afstandsdrempel. Voor een abonnement van deze omvang is dat vaak
geen breekpunt, maar het is goed om te weten.

**Vraag om:** Nederlands recht en de Nederlandse rechter. Grote leveranciers
geven hier zelden op toe; schat in of het de moeite van het vragen waard is.

---

### 🟢 Belangrijke afspraken

- **Betaling:** maandelijks automatisch afgeschreven. Houd de betaalgegevens actueel, anders wordt de dienst direct opgeschort.
- **Gegevens meenemen:** je kunt je gegevens altijd exporteren, en tot 30 dagen na het einde. Plan de export vóór je opzegt.
- **Beschikbaarheid:** 99,5% per maand. Compensatie gaat als tegoed op het account, niet in geld.

---

### 💡 Onderhandelingsplan

| Vlag | Vraag | Zo breng je het |
|------|-------|-----------------|
| Aansprakelijkheidsplafond | Naar 12 maanden (€ 2.400) of een vast minimum bij beveiligingsincidenten | "We werken met klantgegevens, het plafond moet passen bij het werkelijke risico" |
| Opzegvenster | Naar 30 dagen | "60 dagen is krap voor een klein team, 30 is gebruikelijker" |
| Licentie op gegevens | Alleen geanonimiseerd en samengevoegd, plus verwerkersovereenkomst | "Onze klantafspraken beperken wat we met hun projectgegevens mogen doen" |
| Hersteltermijn | 15 dagen na ingebrekestelling | "We willen een probleem kunnen oplossen voordat de toegang dichtgaat" |
| Toepasselijk recht | Nederlands recht | "We zijn een Nederlands bedrijf met Nederlandse klanten" |

---

- *Dit is een zakelijke leesbeurt, geen juridisch advies. Punt 1 (aansprakelijkheid) en punt 3 (gegevens en verwerkersovereenkomst) zijn het waard om vóór het tekenen aan een jurist voor te leggen.*

---

## DOCX met wijzigingen

Een DOCX met deze voorgestelde wijzigingen als bijgehouden wijzigingen is
geëxporteerd naar: `contract-review-redline-2026-05-01.docx`
