> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Opmaak van de uitvoer

Eerst de samenvatting in de chat, dan de XLSX, en pas na goedkeuring in het CRM.

---

## Samenvatting in de chat

```
## Lijst potentiële klanten: <aantal> bedrijven

<Eén zin over wat het profiel bleek te zijn.>

### Begin met deze

1. **<Bedrijf>** (<rechtsvorm>): <grootte, plaats> · <het signaal, met datum en bron>
   <Naam contact, functie, hoe je ze bereikt>
2. ...

<Tot en met 10.>

### Over deze lijst

Gemaakt op basis van <n> van je klanten. Profiel: <één regel>.
Gevonden via <Apollo | Clay | onderzoek op internet>. <aantal> bedrijven haalden de lat;
<n> andere zijn gevonden en geschrapt omdat ze slecht pasten.
<aantal> zijn eenmanszaak of vof: mailen alleen met toestemming, zie de kolom Grondslag.

<Volledige lijst als XLSX bijgevoegd, met alle kolommen.>
```

Tien in de chat is het goede aantal. Zoveel leest een ondernemer echt voordat hij beslist of de lijst iets is.

---

## Uitgewerkt voorbeeld (fictief)

```
## Lijst potentiële klanten: 47 bedrijven

Je beste klanten zijn zakelijke vastgoedbeheerders met 3 tot 15 panden binnen
40 km, die via een aanbeveling binnenkwamen. Niet de spoedklussen bij particulieren
die het grootste deel van je werk uitmaken.

### Begin met deze

1. **Vastgoedbeheer De Waard** (B.V.): 6 panden, 30 km · Vroeg op 14-03 een
   vergunning aan voor een zevende (gemeentelijke bekendmaking). Hun huidige
   installateur kreeg dit kwartaal drie reviews van 2 sterren.
   Sanne de Waard, directeur · direct nummer geverifieerd

2. **Beheer Noord** (B.V.): 9 panden, 18 km · Vacature voor een facilitair
   manager, geplaatst 02-04. Deelt een huurder met je klant Elzenhof Vastgoed,
   mogelijk een warme introductie.
   Mark Ilić, hoofd bedrijfsvoering · mailadres afgeleid, niet geverifieerd

3. **Stichting Fairwonen** (stichting): 4 panden, 37 km · Opende in februari
   een tweede locatie.
   Contact onbekend, alleen het algemene nummer

### Over deze lijst

Gemaakt op basis van 340 van je klanten. Profiel: zakelijke vastgoedbeheerders,
3 tot 15 panden, binnen 40 km, via aanbeveling, eerst een onderhoudscontract.
Gevonden via onderzoek op internet (Apollo niet gekoppeld): bekendmakingen van
vergunningen, het KvK-handelsregister, een ledenlijst en reviewplatforms.
47 bedrijven haalden de lat; 61 andere zijn gevonden en geschrapt omdat ze slecht pasten.

Volledige lijst als XLSX bijgevoegd.
```

Let op rij 3. Contact onbekend, toch gehouden, eerlijk gemarkeerd. Misschien kent de ondernemer ze al.

---

## Kolommen van de XLSX

In deze volgorde. De eerste zeven worden gebruikt; de rest is bewijs.

| Kolom | Toelichting |
|---|---|
| Plaats | 1 tot n |
| Bedrijf | |
| Waarom nu | Het signaal in één zin, met datum |
| Contact | Naam en functie, of "onbekend" |
| Contactroute | Mail, telefoon, of de weg om er een te vinden |
| Betrouwbaarheid contact | geverifieerd · afgeleid · onbekend |
| Rechtsvorm en grondslag | bv/nv/stichting/vereniging (gerechtvaardigd belang) · eenmanszaak/vof/zzp (alleen met toestemming) · onbekend |
| KvK-nummer | Alleen als het uit het register komt; nooit verzonnen |
| Fitscore | 0 tot 10 |
| Signaalscore | 0 tot 10 |
| Bereikbaarheidsscore | 0 tot 10 |
| Totaalscore | |
| Grootte | Medewerkers, vestigingen of omzetklasse |
| Locatie | Plaats en afstand tot de ondernemer in km |
| Bron signaal | Waar de aanleiding vandaan komt, met link waar die bestaat |
| Warme route | Gezamenlijke klant of connectie, als die er is |
| Notities | Alles wat hierboven niet paste |

Zet de kopregel vast. Sorteer aflopend op totaalscore. Zet scores als getal, niet als tekst, met de komma als decimaalteken (landinstelling `nl-NL`).

---

## In het CRM zetten

Alleen na een uitdrukkelijk ja, en pas nadat je precies hebt gezegd wat er gebeurt:

```
Klaar om toe te voegen aan HubSpot: 47 bedrijven en 39 contacten, met het label
"leadlijst-2026-07". Er wordt niets bestaands aangepast. Zeg "ga" en ik maak ze aan.
```

Noem het label. Bevestig dat er niets bestaands verandert. Een slechte massa-import kost uren om terug te draaien, en de ondernemer kan hem zelf niet vooraf bekijken.

Weigert hij, dan is de XLSX het resultaat. Dat is een volledig resultaat, geen gedeeltelijk.

---

## Betrouwbaarheid van het contact is niet optioneel

Elke contactrij heeft zijn betrouwbaarheid.

- **geverifieerd**: het adres of nummer komt uit een bron die het bevestigt
- **afgeleid**: samengesteld uit een patroon, zoals een standaard mailformaat
- **onbekend**: geen route gevonden

In grote aantallen naar afgeleide adressen sturen, is hoe een domein als spam gemarkeerd raakt. Die schade duurt maanden en raakt ook de echte klantmail van de ondernemer. Markeer het, zodat de stap voor berichten het anders kan behandelen.
