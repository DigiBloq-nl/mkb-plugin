> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen bij lead-triage

---

## Valkuil: alleen "pijplijn" start een volledige scoring terwijl de gebruiker een stand van zaken wil

**Waarom het telt:** "pijplijn" alleen is dubbelzinnig. De ondernemer wil misschien totalen per dealfase, geen gescoorde bellijst.

### ✗ Slecht
```
Gebruiker: "hoe staat mijn pijplijn ervoor?"
Claude: [voert de volledige scoring uit, geeft een gerangschikte lijst van 12 leads]
```

### ✓ Goed
```
Gebruiker: "hoe staat mijn pijplijn ervoor?"
Claude: "Kort overzicht van de pijplijn (dealfases en totale waarde) of een
         geprioriteerde bellijst voor vandaag?"
```

---

## Valkuil: oude betrokkenheidsgegevens blazen scores op

**Waarom het telt:** `hs_email_open` telt op: geopende mails van een campagne van een jaar geleden laten een koude lead er warm uitzien.

### ✗ Slecht
```
Lead heeft 20 keer geopend (allemaal 11 maanden geleden). Scoort 25/25 op betrokkenheid.
Staat op 1. De ondernemer belt; de lead kent het merk niet meer.
```

### ✓ Goed
```
Beperk betrokkenheidssignalen tot 30 dagen. Zijn alle signalen ouder dan 30 dagen,
dan is de score voor betrokkenheid 0 en staat bij het gesprekspunt:
"De signalen zijn oud (laatste: [datum]): benader dit als koude acquisitie."
```

---

## Valkuil: klanten staan in de leadlijst

**Waarom het telt:** een `Customer` of `Evangelist` bellen alsof het een potentiële klant is, is gênant.

### ✗ Slecht
```
Filter op lifecycle niet toegepast → bestaande klant staat op 2 in de lijst.
```

### ✓ Goed
```
Filter strikt: lifecyclestage = alleen Lead of MQL.
Heeft een contact een lege lifecycle stage, neem hem dan op met een waarschuwing:
"⚠ Lifecycle stage niet ingevuld: controleer of dit een lead is voordat je belt."
```

---

## Valkuil: iemand op de lijst die zich heeft afgemeld

**Waarom het telt:** wie zich heeft afgemeld of bezwaar heeft gemaakt, opnieuw benaderen gaat tegen de AVG en de Telecommunicatiewet in, en kost vertrouwen.

### ✗ Slecht
```
Contact met hs_email_optout = true staat op 3, met een klaargezette opvolgmail.
```

### ✓ Goed
```
Contacten met een afmelding of bezwaar gaan eruit vóór het scoren.
"2 contacten weggelaten: afgemeld of bezwaar gemaakt."
```

Zie `../../outreach-composer/reference/koude-acquisitie.md`.

---

## Valkuil: belmomenten voorstellen die botsen met bestaande afspraken

**Waarom het telt:** een tijd voorstellen waarop de ondernemer al bezet is, kost meteen vertrouwen.

### ✗ Slecht
```
Claude stelt "dinsdag 14:00 tot 14:30" voor zonder de agenda te bekijken.
De ondernemer heeft op dat moment al een klantgesprek.
```

### ✓ Goed
```
Haal de agenda van de komende twee werkdagen op voordat je een moment voorstelt.
Stel alleen blokken voor zonder bestaande afspraak binnen 15 minuten ervoor of erna.
Is er geen vrij blok, zeg dat en bied aan verder vooruit te kijken.
```
