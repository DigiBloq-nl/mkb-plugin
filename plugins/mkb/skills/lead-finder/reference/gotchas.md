> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen

Fouten die een lijst opleveren die niemand belt, of erger, een die de ondernemer schaadt. Voorbeelden zijn fictief.

---

## Valkuil: de ondernemer vragen zijn ideale klant te beschrijven

**Waarom het telt:** ondernemers beschrijven aan wie ze zouden willen verkopen. De gegevens beschrijven wie echt betaalt. Die verschillen op een manier die ertoe doet, en dat verschil is meestal het hele inzicht.

### Slecht

```
Claude:      "Wie is je ideale klant?"
Ondernemer:  "Middelgrote zakelijke klanten, eigenlijk iedereen die kwaliteit waardeert."
```

Dat levert een zoekopdracht zonder bruikbare filters op.

### Goed

```
Claude:      [leest 340 klanten uit het boekhoudpakket, rangschikt op waarde, vergelijkt de kwarten]
             "Je beste klanten zijn zakelijke vastgoedbeheerders met 3 tot 15 panden
             binnen 40 km, binnengekomen via een aanbeveling. Je slechtste zijn spoedklussen
             bij particulieren via zoekadvertenties. Klopt dat?"
Ondernemer:  "Ja, maar boven de 15 panden gaan ze naar de grote regionale bedrijven."
```

De ondernemer corrigeert het profiel; hij hoeft het niet te bedenken.

---

## Valkuil: de lijst van vijfhonderd rijen

**Waarom het telt:** een enorme lijst schuift het kwalificeren terug naar de ondernemer, en dat werk wilde hij juist kwijt. Hij opent hem, weet niet waar te beginnen, en opent hem nooit meer.

### Slecht

Elk bedrijf in de categorie binnen 80 km schrapen. 512 rijen leveren.

### Goed

Veertig tot zestig rijen, elk met een reden om te bellen, gesorteerd op score. Zeg wat er geschrapt is en waarom:

```
47 bedrijven haalden de lat; 61 andere zijn gevonden en geschrapt omdat ze slecht pasten.
```

---

## Valkuil: een verzonnen mailadres

**Waarom het telt:** dit is de schadelijkste fout in de skill. In grote aantallen naar geraden adressen sturen, laat het verzenddomein van de ondernemer markeren. Dat schaadt zijn echte klantmail maandenlang, en hij legt het verband niet met een leadlijst van zes weken eerder.

### Slecht

```
Contact: sanne.dewaard@vastgoed-dewaard.example
```

Samengesteld uit een naampatroon en als feit gepresenteerd.

### Goed

```
Contact:         Sanne de Waard, directeur
Route:           sanne.dewaard@vastgoed-dewaard.example
Betrouwbaarheid: afgeleid, op patroon van twee andere adressen bij dit bedrijf,
                 niet geverifieerd
```

De stap voor berichten daarna behandelt afgeleide adressen anders. Dat kan alleen als de betrouwbaarheid eerlijk is.

---

## Valkuil: een eenmanszaak als zakelijke lead behandelen

**Waarom het telt:** de ACM behandelt een eenmanszaak, vof of zzp'er als natuurlijk persoon `[te controleren]`, dus behandel ze als consument (opt-in): koud mailen alleen met toestemming. Zie `../../outreach-composer/reference/koude-acquisitie.md`. Staat zo'n bedrijf zonder markering op de lijst, dan mailt de ondernemer straks in strijd met de regels.

### Slecht

```
Hendriks Onderhoud · 2 medewerkers · past goed · mailadres geverifieerd
```

### Goed

```
Hendriks Onderhoud (eenmanszaak, KvK) · 2 medewerkers · past goed
Grondslag: koud mailen alleen met toestemming; bellen of via een introductie
```

Zie `../../outreach-composer/reference/koude-acquisitie.md`.

---

## Valkuil: een verzonnen koopsignaal

**Waarom het telt:** de ondernemer opent het gesprek met het signaal. Klopt het niet, dan is het gesprek meteen voorbij en vertrouwt hij geen enkele rij op de lijst meer.

### Slecht

```
Waarom nu: groeit waarschijnlijk, gezien de trends in de branche
```

Dat is een gok verkleed als feit.

### Goed

```
Waarom nu: vroeg op 14-03 een vergunning aan voor een zevende pand (gemeentelijke bekendmaking)
```

Of, eerlijk:

```
Waarom nu: geen concrete aanleiding gevonden. Past goed, koude benadering
```

Een rij zonder signaal is prima. Een rij met een verzonnen signaal niet.

---

## Valkuil: in het CRM schrijven zonder goedkeuring

**Waarom het telt:** een massa-import van 47 bedrijven en 39 contacten in een werkend CRM kost uren om terug te draaien als de ondernemer het niet wilde, en hij heeft geen knop om het ongedaan te maken.

### Slecht

De records aanmaken en het daarna melden.

### Goed

Zeg precies wat er wordt aangemaakt, inclusief het label en de bevestiging dat er niets bestaands verandert. Wacht op een ja.

---

## Valkuil: opgeheven bedrijven op de lijst

**Waarom het telt:** lijsten verouderen. Drie mislukte telefoontjes achter elkaar en de ondernemer legt de lijst weg, hoe goed rij 4 tot 47 ook zijn.

### Slecht

De ledenlijst van de vereniging voor waar aannemen.

### Goed

Bevestig voordat een bedrijf op de lijst komt dat het nog bestaat en actief lijkt (website, KvK-handelsregister). Dat is snel, en het beschermt de eerste tien rijen, de enige die de kans krijgen om vertrouwen te verdienen.

---

## Valkuil: een ontbrekende Apollo-koppeling als blokkade zien

**Waarom het telt:** de meeste ondernemers in dit segment hebben geen databron gekoppeld en zullen dat ook nooit doen. Als de skill zonder vastloopt, werkt hij niet voor het grootste deel van zijn publiek.

### Slecht

```
"Ik heb een Apollo-koppeling nodig om een lijst met potentiële klanten te maken."
```

### Goed

```
"Apollo is niet gekoppeld, dus ik maak dit uit openbare bronnen: bekendmakingen
van vergunningen, het KvK-handelsregister, een ledenlijst en reviewsites. Reken op
een kortere lijst dan een databron zou geven, maar elke rij is er een die ik echt
heb gecontroleerd."
```

Lijsten uit openbare bronnen zijn per rij vaak beter. Zeg dat gewoon, in plaats van je te verontschuldigen voor de route.
