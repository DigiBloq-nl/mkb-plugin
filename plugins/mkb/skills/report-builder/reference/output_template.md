> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Opmaak van de uitvoer

Twee stukken bij elke run: een samenvatting in de chat, dan een XLSX-werkmap. De samenvatting is het product. De werkmap is de bijlage.

---

## De samenvatting in de chat

```
## <Naam van het rapport>: <periode>

<Eén zin: het belangrijkste wat dit rapport zegt.>

**<Cijfer 1>**: <waarde>, <verschil met de vergelijking>
**<Cijfer 2>**: <waarde>, <verschil met de vergelijking>
**<Cijfer 3>**: <waarde>, <verschil met de vergelijking>

### Wat opvalt

- <Bevinding, met het specifieke record of de groep en het getal>
- <Bevinding>
- <Bevinding>

### Om naar te kijken

- <Alles wat een beslissing vraagt, met de voorgestelde volgende stap>

<Werkmap bijgevoegd. Tabbladen: overzicht, een per groep cijfers, ruwe gegevens.>
```

Hooguit drie bevindingen. Een samenvatting met negen punten is een tabel met extra stappen.

---

## Uitgewerkt voorbeeld

Fictief bedrijf met drie vestigingen.

```
## Maandagpakket: week 30 (20-07 t/m 26-07)

Zwolle is de enige vestiging onder vorig jaar, en de reden dat de totale omzet gelijk blijft.

**Omzet**: € 43.200 exclusief btw, 2% meer dan dezelfde week vorig jaar
**Debiteuren ouder dan 30 dagen**: € 18.400, verdeeld over 6 facturen
**Loonkosten**: 31% van de omzet, was 28%

### Wat opvalt

- Zwolle deed € 6.100, 22% minder dan vorig jaar. Elke andere vestiging zit hoger.
- De loonkosten gingen voor het eerst in negen weken boven 30%, door overwerk in Deventer.
- Bouwbedrijf De Kade staat open met € 4.200, 47 dagen over de vervaldatum, geen betaling sinds 12 mei.

### Om naar te kijken

- De daling in Zwolle loopt nu vier weken, geen uitschieter van één week. Kijk naar
  bezetting of lokale concurrentie voordat het het verhaal van het kwartaal wordt.

Werkmap bijgevoegd. Tabbladen: overzicht, omzet per vestiging, debiteuren, loonkosten, ruwe gegevens.
```

Let op wat de samenvatting doet: ze noemt de vestiging, geeft het getal, zegt hoe lang de trend loopt en stelt een volgende stap voor. "De omzet was wisselend" had niets gezegd.

---

## De XLSX-werkmap

De volgorde van de tabbladen telt: ondernemers openen het eerste tabblad en stoppen daar vaak.

1. **Overzicht:** dezelfde cijfers als in de samenvatting, als nette tabel met vergelijkingen
2. **Eén tabblad per groep cijfers:** omzet per vestiging, debiteuren, loonkosten
3. **Ruwe gegevens:** alles wat is opgehaald, onbewerkt, zodat de ondernemer of de accountant de berekening kan nalopen

Opmaakregels die een werkmap bruikbaar maken:

- Kopregel vet en vastgezet
- Bedragen als bedrag (`€ #.##0,00` of landinstelling `nl-NL`), percentages als percentage, geen kale decimale getallen
- Verschillen in een eigen kolom, niet in de waardecel gepropt
- Negatieve getallen consequent tussen haakjes of in rood
- Een voetregel op elk tabblad met de bron en het tijdstip van ophalen, en of bedragen inclusief of exclusief btw zijn

Bouw de werkmap met een script in plaats van cellen met de hand te vullen. Dat is sneller en draait volgende maand precies hetzelfde.

---

## Als gegevens ontbreken

Laat nooit stil een cijfer weg. Een ontbrekende rij leest als een gegevensprobleem waar de ondernemer naar gaat zoeken.

```
**Loonkosten**: n.v.t. (loonkostenrekeningen deze run niet beschikbaar uit de administratie)
```

Noem daarna elke niet-beschikbare bron één keer, onderaan:

```
Niet beschikbaar deze run: loonkostenrekeningen uit de administratie, Stripe (toegang verlopen).
De rest is zonder problemen opgehaald.
```

---

## Halve periodes

Een cijfer over de maand tot nu toe tegenover een hele vorige maand ziet er altijd uit als een instorting. Vergelijk gelijke periodes, of zet het erbij:

```
**Omzet**: € 21.400 in juli tot en met de 27e (vorige maand tot dezelfde dag: € 19.800, dus 8% hoger)
```

Zet nooit een halve periode tegenover een hele zonder het te zeggen. Die ene fout heeft ondernemers in paniek gebracht over een getal dat prima was.
