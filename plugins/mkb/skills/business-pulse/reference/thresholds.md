> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Grenzen

Grenzen voor rood, geel en groen per onderdeel van de pols. Dit zijn startwaarden voor het mkb; pas ze aan op de echte doelen en plannen van de ondernemer.

Elke grens met `# TODO: bevestigen met de ondernemer` levert bovenaan de eerste pols een opmerking op, zodat de ondernemer weet dat hij die kan bijstellen.

Bedraggrenzen staan in de valuta van het bedrijf (`../../../shared/currency-and-locale.md`): "200" betekent 200 in de valuta waarin het bedrijf factureert, meestal euro. Het zijn grenzen voor oplettendheid, geen wettelijke grenzen, en ze hoeven niet te worden omgerekend.

---

## Geld en financiën

**Hoe lang het geld nog meegaat**
- 🟢 6 maanden of meer  # TODO: bevestigen met de ondernemer
- 🟡 3 tot 6 maanden
- 🔴 minder dan 3 maanden

**Omzettrend (ten opzichte van vorige maand)**
- 🟢 0% of meer (gelijk of groeiend)
- 🟡 -5% tot 0%
- 🔴 minder dan -5%

**Ouderdomsanalyse debiteuren**
- 🟢 Geen facturen meer dan 30 dagen over de vervaldatum
- 🟡 Een factuur 31 tot 60 dagen over de vervaldatum
- 🔴 Een factuur 61 dagen of meer over de vervaldatum, OF de bak 61+ is meer dan 10% van het totaal aan debiteuren

**Grens voor "te laat"**: elke factuur die meer dan 30 dagen over de vervaldatum is, wordt in de pols met naam genoemd, niet alleen geteld. De betalingstermijn zelf staat in de overeenkomst of de algemene voorwaarden van de ondernemer (`../../../shared/nl-fiscaal-kader.md`); deze 30 dagen is een aandachtsgrens, geen wettelijke termijn.

---

## Omzet en verkoop

**Verkooptrend 7 dagen (tegenover de 7 dagen daarvoor)**
- 🟢 0% of meer
- 🟡 -10% tot 0%
- 🔴 minder dan -10%

**Mislukte betalingen**
- 🟡 Een mislukte betaling boven 200
- 🔴 Een mislukte betaling boven 1.000, of 3 of meer mislukkingen in de week

---

## Pijplijn

**Dekking van de pijplijn** (gewogen pijplijn gedeeld door het omzetdoel per maand)  # TODO: doel bevestigen met de ondernemer
- 🟢 2 keer het maanddoel of meer
- 🟡 1 tot 2 keer
- 🔴 minder dan 1 keer

**Stilgevallen deal**: 7 dagen of langer geen activiteit, melden  # TODO: de ondernemer wil misschien 14 dagen
**Verschoven deal**: open deal met een sluitdatum in het verleden, altijd melden

---

## Aandachtslijst

Geen getalsgrenzen: elke escalatie of klacht in mail of Slack komt in beeld. Hoe ernstig het is, hangt van de situatie af; laat het zien en laat de ondernemer beslissen.

---

## Totale status

De totale status van de pols is de slechtste status van de onderdelen. Uitzondering: noemt een risico een concrete klant met een bedrag en een deadline binnen 7 dagen, dan wordt de totale status 🔴, ongeacht de kleuren van de onderdelen.

---

## Wanneer bijstellen

Kijk er na 4 weken gebruik opnieuw naar. De startwaarden zijn voorzichtig: bij een gezond bedrijf voelt het alsof alles altijd 🟢 is. Stel ze scherper zodat ze laten zien waar de ondernemer echt iets wil doen.
