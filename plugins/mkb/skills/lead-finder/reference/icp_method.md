> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Het ideale klantprofiel afleiden

Het profiel komt van klanten die al betalen, niet uit de beschrijving van de ondernemer. Ondernemers beschrijven wat ze willen; de gegevens beschrijven de werkelijkheid, en die twee verschillen meestal op een belangrijk punt.

---

## De methode

**1. Haal elke klant op met de omzet erbij.**

Uit het boekhoudpakket (Digibloq, Moneybird, Xero, Zoho Books, of een export uit Exact Online of e-Boekhouden): klantnaam, totale omzet, datum van de eerste factuur, gemiddeld aantal dagen tot betaling. Uit HubSpot: branche, grootte, herkomst, doorlooptijd van deals. Uit een geüploade CSV: welke kolommen er ook zijn. Let op het verschil tussen omzet exclusief en inclusief btw; vergelijk nooit door elkaar (`../../../shared/boekhoudpakket-valkuilen.md`).

**2. Rangschik op waarde, niet alleen op omzet.**

Een klant die je wilt hebben, betaalt goed, betaalt op tijd en blijft. Rangschik op alle drie:

```
waarde = totale omzet x duur van de relatie in jaren, met aftrek voor traag betalen
```

Een klant van € 40.000 die 70 dagen over betalen doet en na een jaar vertrok, is niet beter dan een klant van € 22.000 in zijn vierde jaar die binnen 12 dagen betaalt.

**3. Splits het beste en het slechtste kwart.**

Neem de bovenste 25% en de onderste 25%. Het midden zegt niets.

**4. Zoek wat ze onderscheidt.**

Vergelijk op elke beschikbare dimensie:

- Branche of vak
- Bedrijfsgrootte: medewerkers, vestigingen, omzetklasse
- Ligging: afstand tot de ondernemer, stad of platteland
- Hoe ze binnenkwamen: aanbeveling, zoekmachine, advertentie, binnengelopen
- Wat ze als eerste kochten
- Seizoen of maand waarin ze binnenkwamen

Bruikbaar is een dimensie waarop de twee kwarten echt verschillen. Zijn beide kwarten gelijk verdeeld over branches, dan hoort branche niet in het profiel; zeg dat, in plaats van het voor de volledigheid op te nemen.

**5. Schrijf het profiel in de taal van de ondernemer.**

```
Beste klanten zien er zo uit:
  <branche of vak>, <grootteklasse>, <ligging>
  meestal binnengekomen via <kanaal>
  eerste aankoop is meestal <product of dienst>

Slechtste klanten zien er zo uit:
  <het tegenpatroon, als dat duidelijk is>
```

Het tegenpatroon telt net zo zwaar als het patroon. "Iedereen onder de 10 medewerkers vertrekt binnen een jaar" bespaart meer geld dan elk doelgroepcriterium.

---

## Uitgewerkt voorbeeld (fictief)

Klantenexport van een installatiebedrijf (klimaattechniek), 340 rijen.

**Het beste kwart had gemeen:** zakelijke vastgoedbeheerders, 3 of meer panden, binnen 40 km, binnengekomen via een aanbeveling, eerste opdracht was een onderhoudscontract en geen reparatie.

**Het slechtste kwart had gemeen:** particulieren met één woning, binnengekomen via een zoekadvertentie, eerste opdracht was een spoedreparatie.

**Teruggegeven profiel:**

```
Beste klanten zien er zo uit:
  Zakelijke vastgoedbeheerders met 3 of meer panden, binnen 40 km.
  Meestal binnengekomen via een aanbeveling.
  Eerste opdracht is een onderhoudscontract, geen storingsmelding.

Slechtste klanten zien er zo uit:
  Particulieren met één woning via een zoekadvertentie, voor een spoedreparatie.
  Ze betalen één keer en komen nooit terug.
```

De correctie van de ondernemer: "Klopt, maar beheerders met meer dan zo'n 15 panden gaan naar de grote regionale bedrijven. Zet er een grens op."

Die correctie is meer waard dan de hele verrijkingsstap, en hij komt alleen boven als je het profiel teruglaat zien.

---

## Als er weinig gegevens zijn

Sommige ondernemers hebben twintig klanten en geen CRM. De methode werkt nog steeds, alleen met de hand: lees de twintig, vraag welke vijf hij zou willen klonen, en zoek wat die vijf gemeen hebben.

Met minder dan ongeveer tien klanten is het eerlijke antwoord dat er nog geen statistisch patroon is. Zeg dat, en bouw het profiel op het oordeel van de ondernemer. Verkoop een vermoeden niet als analyse.

---

## Wat niet in het profiel hoort

**Alles waar de ondernemer niets mee kan.** "Bedrijven met een sterke interne cultuur" is geen doelgroepcriterium.

**Dimensies waarop top en onderkant hetzelfde zijn.** Die maken het profiel grondig ogend en de zoekopdracht slechter.

**Meer dan vijf criteria.** Elk extra filter verkleint de uitkomst sterk. Vijf is meestal genoeg om vergelijkbare bedrijven te vinden; acht vindt niemand.
