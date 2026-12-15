> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Opmaak van de uitvoer

Toon de reeks ter goedkeuring voordat er iets in de wachtrij gaat. De ondernemer leest bericht 1 aandachtig en scant de rest; richt de uitvoer daarop in.

---

## Opbouw

```
## Mailreeks: <voor wie>

Stijl:      <één regel over wat is overgenomen, of dat er net een profiel is gemaakt>
Aanleiding: <het concrete punt waarop dit rust, en de bron>
Grondslag:  <rechtsvorm ontvanger en grond: klant / toestemming / gerechtvaardigd belang (bedrijf) / onbekend>

### Bericht 1: gaat direct

Onderwerp: <onderwerp>

<volledige tekst van het bericht, met afmeldzin>

### De rest van de reeks

| # | Dag | Onderwerp | Invalshoek |
|---|---|---|---|
| 2 | +4 | <onderwerp> | <één regel> |
| 3 | +11 | <onderwerp> | <één regel> |
| 4 | +21 | <onderwerp> | <één regel> |

<De volledige tekst van bericht 2 tot 4 krijg je op verzoek, zeg het maar.>

### Voordat dit verstuurd wordt

<aantal> berichten aan <ontvanger(s)>, vanaf <account>, verspreid over <n> dagen.
<Eventuele waarschuwingen over de betrouwbaarheid van contactgegevens of de grondslag.>

Wil je iets aanpassen, of zal ik het inplannen?
```

---

## Uitgewerkt voorbeeld (fictief)

```
## Mailreeks: Vastgoedbeheer De Waard B.V. (Sanne de Waard)

Stijl:      Volgens je profiel: korte zinnen, "Eerlijk gezegd", "Groet, Ruud".
Aanleiding: Omgevingsvergunning aangevraagd voor het pand aan de Lindelaan, 14-03 (gemeentelijke bekendmaking).
Grondslag:  B.V. (KvK in CRM), gerechtvaardigd belang; afmeldzin staat erin.

### Bericht 1: gaat direct

Onderwerp: Lindelaan

Hoi Sanne,

Ik zag in de bekendmakingen van de gemeente dat jullie een vergunning hebben
aangevraagd voor het pand aan de Lindelaan. Gefeliciteerd.

Eerlijk gezegd schrijf ik je hierom: we doen voor zes andere vastgoedbeheerders
in de regio het onderhoud van alle panden onder één servicecontract. Dat valt
meestal goedkoper uit dan losse contracten per pand.

Tien minuten bellen op donderdag?

Groet, Ruud

Liever geen mail meer van mij? Laat het weten, dan haal ik je van mijn lijst.

### De rest van de reeks

| # | Dag | Onderwerp | Invalshoek |
|---|---|---|---|
| 2 | +4 | Re: Lindelaan | Een andere beheerder ging van 9 contracten naar 1 (resultaat uit eigen klantdossier) |
| 3 | +11 | Let op: regelwijziging koudemiddelen | Nuttige waarschuwing over een wijziging in de regels, hoe dan ook bruikbaar |
| 4 | +21 | Laatste bericht van mij | Netjes afsluiten, deur blijft open |

De volledige tekst van bericht 2 tot 4 krijg je op verzoek, zeg het maar.

### Voordat dit verstuurd wordt

4 berichten aan Sanne de Waard (sanne@vastgoed-dewaard.example, geverifieerd),
vanaf ruud@bosman-installatie.example, verspreid over 21 dagen.

Wil je iets aanpassen, of zal ik het inplannen?
```

De cijfers in bericht 2 komen alleen uit een echt resultaat van de ondernemer. Is er geen, dan kies je een andere invalshoek; verzin nooit een besparing of een klant.

---

## Voor een lijst

Gaat de reeks naar een lijst in plaats van één persoon, toon dan één volledig uitgewerkt voorbeeld en het plan voor personalisatie:

```
## Mailreeks: 12 potentiële klanten van de lijst van juli

Stijl:    Volgens je profiel.
Opbouw:   dezelfde reeks van 4 berichten voor alle 12.
Personalisatie: elk bericht 1 opent met de eigen aanleiding van dat bedrijf.
Geen gedeelde opening, geen samenvoegvelden.

### Volledig uitgewerkt voorbeeld: Vastgoedbeheer De Waard B.V.

<bericht 1 volledig>

### Hoe de andere 11 openen

| Bedrijf | Rechtsvorm | Bericht 1 opent met |
|---|---|---|
| Beheer Noord B.V. | B.V. | Vacature facilitair manager, 02-04 |
| Stichting Fairwonen | Stichting | Tweede locatie geopend in februari |
| Hendriks Onderhoud | Eenmanszaak | NIET MAILEN: natuurlijk persoon, geen toestemming |
| Elzenhof Beheer | Onbekend | Geen aanleiding gevonden, rechtsvorm onbekend: eerst controleren |
| ... | | |

### Voordat dit verstuurd wordt

40 berichten aan 10 contacten verspreid over 21 dagen, vanaf ruud@bosman-installatie.example.

Let op: 1 van de 12 is een eenmanszaak zonder toestemming en gaat niet mee.
1 van de 12 heeft een onbekende rechtsvorm: eerst nakijken in het CRM of bij de KvK.
3 van de 10 contacten zijn afgeleid, niet geverifieerd: Beheer Noord, Delta Park, Zonneveld.
  Bevestig die adressen eerst. Veel bounces schaden je verzenddomein maandenlang,
  ook voor je mail aan bestaande klanten.

Alle 10 goedkeuren, alleen de 7 geverifieerde, of iets aanpassen?
```

**Scheid in de goedkeuring altijd geverifieerd van afgeleid, en wie wel mag van wie niet.** Zo heeft de ondernemer een echte keuze in plaats van alles of niets, en de risico's voor het verzenddomein en de wet kun je niet van hem verwachten dat hij die kent.

---

## Alleen concepten

Zonder mailkoppeling is het resultaat tekst om te plakken. Zeg dat zonder excuses:

```
Er is geen mail gekoppeld, dus dit zijn concepten om in je eigen mail te plakken.
Volgorde en moment staan bij elk bericht. Als je laat weten wat eruit is, houd ik het bij.
```

Geef elk bericht een eenvoudige kop met de verzenddag, zodat de ondernemer de reeks met de hand kan afwerken.

---

## Na aanpassingen

Verwerk elke correctie in `../../../shared/voice-profile.md` en bevestig in één regel:

```
Aangepast. "Even ter opvolging" is uit bericht 2 en staat in je schrijfstijlprofiel,
zodat het niet terugkomt.
```

Die laatste zin zorgt ervoor dat de skill voelt alsof hij leert, in plaats van dat hij elke week opnieuw verbeterd moet worden.
