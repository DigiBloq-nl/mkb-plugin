> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen

De fouten waardoor een ondernemer na één slecht concept stopt met deze skill. Voorbeelden zijn fictief.

---

## Valkuil: schrijven voordat je de stem kent

**Waarom het telt:** het eerste concept is waar vertrouwen gewonnen of verloren wordt. Een algemeen, keurig mailtje bevestigt de angst van de ondernemer dat dit als een robot klinkt, en hij gaat weer met de hand schrijven.

### Slecht

```
Ondernemer: "Schrijf een introductiemail voor deze 12 potentiële klanten."
Claude: [schrijft een goed opgebouwde, volledig algemene mail]
```

### Goed

```
Claude: [leest het gedeelde schrijfstijlprofiel: leeg]
        "Voordat ik iets schrijf, wil ik klinken zoals jij. Mag ik je laatste
        20 verstuurde mails aan klanten lezen? Of plak er drie waar je tevreden over was."
```

Eén stap extra, en elk concept daarna profiteert ervan.

---

## Valkuil: een contact met een telefoonnummer en zonder mailadres

**Waarom het telt:** een mail schrijven voor een contact zonder mailadres levert een bericht op dat nooit verstuurd kan worden, en een adres verzinnen of op patroon raden is hoe een verzenddomein gemarkeerd raakt.

### Slecht

```
Ondernemer: "Schrijf ze alle 12."
Claude: [schrijft 12 mails, ook 3 voor contacten met alleen een telefoonnummer]
```

### Goed

```
3 van deze hebben een telefoonnummer en geen mailadres. Daar schrijf ik geen mail
voor. Twee mogelijkheden:

  · Een belscript: dezelfde opening, dezelfde reden, geschreven om uit te spreken
    (alleen als bellen mag; zie koude-acquisitie.md)
  · Terug naar lead-finder om eerst een adres te zoeken

Welke?
```

Schrijf nooit een mail voor een contact zonder mailadres, en raad er nooit een om de lijst compleet te laten lijken.

---

## Valkuil: koud mailen naar wie dat niet mag

**Waarom het telt:** een consument koud mailen zonder toestemming gaat tegen de Telecommunicatiewet in, en een contact dat zich heeft afgemeld opnieuw mailen ook. De ACM behandelt een eenmanszaak, vof of zzp'er als natuurlijk persoon `[te controleren]`, dus behandel ze als consument (opt-in); zie `koude-acquisitie.md`. De ondernemer verwacht dat de skill dit afvangt, niet dat hij het zelf moet weten.

### Slecht

Alle 12 in dezelfde reeks zetten, ook de eenmanszaak zonder toestemming en het contact met een afmelding in HubSpot.

### Goed

```
2 van de 12 gaan niet mee:
  · Hendriks Onderhoud is een eenmanszaak; koud mailen mag alleen met toestemming.
  · Bij Elzenhof Beheer staat een afmelding in HubSpot.
De andere 10 zijn rechtspersonen; daar staat een afmeldzin in elk bericht.
```

De regels staan in `koude-acquisitie.md`.

---

## Valkuil: openen met een compliment

**Waarom het telt:** "Ik volg jullie al een tijdje en ben onder de indruk van wat jullie neerzetten" is de bekendste zin in koude mail. Iedereen stuurt hem, dus hij verraadt in de eerste zin dat het massaverzending is, en wat erna komt wordt niet gelezen.

### Slecht

```
Ik kwam Vastgoedbeheer De Waard tegen en was erg onder de indruk van de
portefeuille die jullie hebben opgebouwd.
```

### Goed

```
Ik zag in de bekendmakingen dat jullie een vergunning hebben aangevraagd voor
het pand aan de Lindelaan. Gefeliciteerd.
```

Een feit wint van een compliment. Het bewijst ook dat iemand echt gekeken heeft.

---

## Valkuil: de lege opvolging

**Waarom het telt:** "Ik zet dit nog even bovenaan je inbox" zegt dat de afzender niets toe te voegen heeft maar toch aandacht wil. Het levert weinig op en kost goodwill.

### Slecht

```
Onderwerp: Re: Lindelaan
Hoi Sanne, even ter opvolging van mijn mail hieronder. Laat je weten wat je ervan vindt?
```

### Goed

```
Onderwerp: Re: Lindelaan
Hoi Sanne, één ding dat ik had moeten noemen. Een andere beheerder ging vorig
jaar van 9 losse contracten naar 1. Zelfde situatie als bij jullie.
Groet, Ruud
```

(Het voorbeeld werkt alleen als het resultaat echt bestaat; zie "een verzonnen resultaat" hieronder.) Elk bericht verdient zijn plek, of het gaat niet.

---

## Valkuil: personalisatie met samenvoegvelden

**Waarom het telt:** ontvangers herkennen een sjabloon meteen. Een bericht dat met twee woorden anders naar elk bedrijf kan, is niet gepersonaliseerd, en het zo noemen is erger dan het gewoon zo versturen.

### Slecht

```
Hoi {{first_name}}, ik zag dat {{company}} mooi werk levert in de
{{industry}}-sector.
```

### Goed

Elk bericht opent met de eigen aanleiding van dat bedrijf. Twaalf potentiële klanten betekent twaalf verschillende eerste regels. Heeft er een geen aanleiding, dan is dat bericht korter en eerlijk koud.

---

## Valkuil: versturen zonder uitdrukkelijke goedkeuring

**Waarom het telt:** mail gaat onder de naam van de ondernemer naar echte klanten en potentiële klanten. Er is geen ongedaan maken. Een verkeerde verzending kan een relatie kosten waar de ondernemer jaren aan heeft gewerkt.

### Slecht

De reeks inplannen omdat de ondernemer "ja, ziet er goed uit" zei over bericht 1.

### Goed

Goedkeuring geldt per lijst en per fase. Zeg wat er gaat gebeuren en wacht op een ja:

```
4 berichten aan Sanne de Waard verspreid over 21 dagen, vanaf ruud@bosman-installatie.example.
Inplannen?
```

Goedkeuring voor bericht 1 is geen goedkeuring voor bericht 2 tot 4.

---

## Valkuil: in grote aantallen naar afgeleide adressen sturen

**Waarom het telt:** dit is hier de schadelijkste fout, en de ondernemer ziet hem niet aankomen. Veel bounces zorgen dat het verzenddomein gemarkeerd wordt. Dat verslechtert maandenlang de bezorging van zijn gewone klantmail, en niemand legt het verband met een mailactie uit juli.

### Slecht

Naar alle 12 sturen, ook de 3 op patroon geraden adressen.

### Goed

```
Let op: 3 van de 12 contacten zijn afgeleid, niet geverifieerd. Bevestig die
eerst. Veel bounces schaden je verzenddomein maandenlang, ook voor je klantmail.

Alle 12 goedkeuren, of alleen de 9 geverifieerde?
```

Geef de ondernemer de echte keuze. Je kunt niet verwachten dat hij het risico kent.

---

## Valkuil: een opvolging na een antwoord

**Waarom het telt:** niets zegt zo duidelijk "geautomatiseerd" als een "even ter opvolging" die twee dagen nadat de ontvanger al geantwoord heeft binnenkomt.

### Slecht

De reeks loopt volgens schema door, wat er ook terugkomt.

### Goed

Elk antwoord stopt de reeks, ook een afwezigheidsmelding tot die verlopen is. Geef de thread aan de ondernemer.

---

## Valkuil: een verzonnen resultaat

**Waarom het telt:** "We hebben een vergelijkbaar bedrijf 30% kosten laten besparen" in een mail die de ondernemer onder eigen naam verstuurt, is een bewering die hij aan de telefoon moet verdedigen. Klopt hij niet, dan is dat een echt probleem, geen stijlkwestie. Misleidende reclame is bovendien niet toegestaan.

### Slecht

```
We hebben tientallen vastgoedbeheerders geholpen tot 30% te besparen op klimaattechniek.
```

Waar komt die 30% vandaan? Nergens.

### Goed

```
Een andere beheerder ging vorig jaar van 9 losse contracten naar 1.
```

Haal het getal uit echte klantgegevens of laat de bewering weg. Heeft de ondernemer geen vergelijkbaar resultaat, beschrijf dan wat hij doet in plaats van bewijs te verzinnen.

---

## Valkuil: twee keer dezelfde correctie

**Waarom het telt:** een ondernemer die in elke lijst "even ter opvolging" moet schrappen, concludeert dat de skill niet leert en gaat weer met de hand schrijven.

### Slecht

De aanpassing in dit concept doorvoeren en verdergaan.

### Goed

Doorvoeren, in het gedeelde schrijfstijlprofiel zetten, en het zeggen:

```
Geschrapt, en in je schrijfstijlprofiel gezet zodat het niet terugkomt.
```
