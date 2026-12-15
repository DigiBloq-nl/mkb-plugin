> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen

Randgevallen bij het nakijken van contracten. Telkens een fout en een goed voorbeeld.

---

## Valkuil: standaardtekst als rode vlag melden

**Waarom het telt:** te veel meldingen leren de ondernemer de samenvatting te negeren. Is alles een rode vlag, dan is niets het.

### ✗ Fout

```
Het contract heeft een gewone wederzijdse geheimhoudingsbepaling van 2 jaar.
Claude: "🔴 Rode vlag: de geheimhoudingsbepaling legt beide partijen verplichtingen op."
```

Een wederzijdse NDA is gangbaar. Dit als rode vlag melden verdrinkt de echte signalen.

### ✓ Goed

```
Het contract heeft een gewone wederzijdse geheimhoudingsbepaling van 2 jaar.
Claude: [slaat het over; meldt het niet]
```

Bewaar rode vlaggen voor bepalingen die echt afwijken. Is een bepaling standaard en redelijk, laat haar weg.

---

## Valkuil: ontbrekende bepalingen vallen buiten de analyse

**Waarom het telt:** voor een mkb-bedrijf is het ontbreken van gangbare bescherming (aansprakelijkheidsplafond, meerwerkregeling, uitsluiting van gevolgschade) vaak gevaarlijker dan een ongunstige bepaling. Dan geldt wat de wet zegt, en dat valt vaak uit in het voordeel van de wederpartij.

### ✗ Fout

```
Het contract heeft geen aansprakelijkheidsplafond.
Claude: [noemt het niet; kijkt alleen naar bepalingen die er staan]
```

De ondernemer tekent in de veronderstelling dat de aansprakelijkheid beperkt is. Dat is niet zo.

### ✓ Goed

```
Het contract heeft geen aansprakelijkheidsplafond.
Claude: "🔴 Ontbreekt: geen beperking van aansprakelijkheid. Dit contract heeft geen
bepaling die je aansprakelijkheid begrenst. Zonder afspraak is je risico in
beginsel onbeperkt. Gebruikelijk is een plafond op het factuurbedrag van de
afgelopen 12 maanden of op wat je verzekering uitkeert. Voorstel: 'De totale
aansprakelijkheid van elke partij is beperkt tot de vergoeding die in de 12
maanden voorafgaand aan de schadeveroorzakende gebeurtenis is betaald of
verschuldigd.'"
```

Behandel ontbrekende maar gangbare bepalingen als rode vlag. Noem ze uitdrukkelijk "Ontbreekt".

---

## Valkuil: grote PDF halverwege afgekapt

**Waarom het telt:** bij contracten van meer dan 20 tot 30 pagina's staan de gevaarlijkste afspraken vaak in bijlagen, schema's of bestelformulieren achterin. Lees je de PDF maar tot pagina 15, dan mis je ze zonder het te merken.

### ✗ Fout

```
De skill leest pagina 1 tot 10 van een raamovereenkomst van 40 pagina's. Bijlage A tot D
(vanaf pagina 28) bevatten de IE-overdracht en het aansprakelijkheidsplafond. De skill
levert een "schone" samenvatting.
```

### ✓ Goed

```
Lees de PDF in delen: pagina 1 tot 10, 11 tot 20, 21 tot 40. Analyseer alle delen voordat
je de samenvatting maakt. Noemt een kop "Bijlage", "Schema" of "Appendix", meld die dan
uitdrukkelijk en zorg dat hij gelezen is.
```

Lees altijd het hele document. Gebruik de parameter `pages` om grote PDF's in delen te lezen.

---

## Valkuil: algemene voorwaarden waarnaar wordt verwezen, maar die er niet bij zitten

**Waarom het telt:** in Nederland staat een groot deel van de afspraken vaak niet in het contract zelf, maar in algemene voorwaarden waarnaar het verwijst (inkoopvoorwaarden van de klant, branchevoorwaarden, leveringsvoorwaarden). Een toets zonder die voorwaarden is half.

### ✗ Fout

```
Het contract zegt: "Op deze overeenkomst zijn de inkoopvoorwaarden van Opdrachtgever van toepassing."
De voorwaarden zitten er niet bij.
Claude: [toetst alleen het contract en meldt niets]
```

### ✓ Goed

```
Claude: "🟡 Het contract verklaart de inkoopvoorwaarden van de opdrachtgever van toepassing,
maar die zitten er niet bij. Daar staan vaak de aansprakelijkheid, de betalingstermijn en
boetes in. Vraag ze op en laat ze me nakijken voordat je tekent. Verwijs je zelf ook naar
je eigen voorwaarden, dan is het de vraag welke gelden; leg dat voor aan een jurist."
```

---

## Valkuil: standaardcontract van de wederpartij tegenover een uitonderhandeld concept

**Waarom het telt:** het advies moet passen bij de onderhandelingspositie. Stevig tegenspreken bij het eerste concept van een start-up is iets anders dan tegenspreken bij het inkoopcontract van een groot concern; dat laatste ligt vaak voor 80% vast.

### ✗ Fout

```
Leverancierscontract van een groot concern met standaard inkoopvoorwaarden.
Claude: "🔴 Deze betalingstermijn van 60 dagen moet naar 30 dagen.
         Hun juristen gaan daar waarschijnlijk mee akkoord."
```

Een onrealistisch advies kost de ondernemer goodwill.

### ✓ Goed

```
Claude: "🟡 Betalingstermijn van 60 dagen. Dat is langer dan gangbaar (30 dagen is
         gebruikelijk), maar komt vaak voor in inkoopcontracten van grote bedrijven.
         Vraag 45 dagen als tussenweg; bij terugkerend werk lukt dat soms.
         Let op: bij een standaardcontract van een groot concern ligt de
         betalingstermijn bij een eerste opdracht vaak vast. Voor termijnen die
         grote bedrijven met mkb-leveranciers afspreken gelden wettelijke grenzen
         (`../../../shared/nl-fiscaal-kader.md`, [te controleren])."
```

Stem het advies af op de verhoudingen. Geel, niet rood. Benoem de werkelijkheid.
