> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen

Fouten die een rapport opleveren dat er goed uitziet en stil fout is. Dat zijn de gevaarlijke: ondernemers sturen deze rapporten door naar banken, aandeelhouders en accountants.

---

## Valkuil: een halve periode vergeleken met een hele

**Waarom het ertoe doet:** op 27 juli lijkt de omzet van de maand tot nu toe tegenover de hele vorige maand een daling van 20%. Dat is het niet. Ondernemers hebben op deze fout personeelsbeslissingen genomen.

### Fout

```
Omzet: € 21.400, 19% lager dan juni
```

Juni was een hele maand. Juli mist nog vier dagen. De vergelijking zegt niets en de ondernemer leest het als een crisis.

### Goed

```
Omzet: € 21.400 in juli tot en met de 27e
       (juni tot en met de 27e: € 19.800, dus 8% hoger)
```

Zelfde gegevens, eerlijke vergelijking, tegenovergestelde conclusie.

---

## Valkuil: dezelfde verkoop twee keer geteld

**Waarom het ertoe doet:** een Shopify-bestelling die via Stripe is betaald en in de administratie is geboekt, bestaat in drie systemen. Optellen over de gekoppelde bronnen blaast de omzet op, soms tot het dubbele of meer.

### Fout

```
Omzet uit administratie + Shopify + Stripe, alle drie opgeteld.
Rapport toont € 129.000. De werkelijke omzet was € 43.000.
```

### Goed

```
Kies één systeem als bron voor de omzet. Zeg welke:

Omzet: € 43.000 exclusief btw (bron: administratie; Shopify en Stripe alleen
       gebruikt voor levering en kosten)
```

Vuistregel: de administratie is de bron voor de omzet als die gekoppeld is. Betaalplatforms leveren kosten en timing. Webwinkels leveren de uitsplitsing per product.

---

## Valkuil: bedragen met en zonder btw door elkaar

**Waarom het ertoe doet:** de administratie boekt omzet exclusief btw, een betaalplatform of kassa toont wat de klant betaalde, inclusief btw. Wie die naast elkaar zet, ziet bij 21% btw een verschil dat niet bestaat.

### Fout

```
Omzet volgens administratie € 43.000, volgens Stripe € 52.030.
Er ontbreekt € 9.030 in de boekhouding.
```

### Goed

```
Omzet € 43.000 exclusief btw (administratie). Stripe toont bedragen inclusief btw;
dat verklaart het verschil grotendeels. Het restant controleer ik per transactie.
```

---

## Valkuil: een groep verdwijnt in plaats van nul te tonen

**Waarom het ertoe doet:** verkocht Zwolle deze week niets en verdwijnt de rij, dan denkt de ondernemer dat de gegevens kapot zijn en gaat hij zoeken. Een nul is informatie; een ontbrekende rij is ruis.

### Fout

```
Omzet per vestiging:
  Deventer   € 18.200
  Apeldoorn  € 19.000
```

Zwolle bestond vorige week nog. Waar is die gebleven?

### Goed

```
Omzet per vestiging:
  Deventer   € 18.200
  Apeldoorn  € 19.000
  Zwolle     € 0        (geen omzet geboekt deze periode)
```

---

## Valkuil: gegroepeerde rijen sluiten niet aan op het totaal

**Waarom het ertoe doet:** een ondernemer die je kolommen optelt en een ander getal krijgt, vertrouwt daarna geen enkel rapport meer.

### Fout

Het totaal en de uitsplitsing publiceren zonder te controleren of ze overeenkomen.

### Goed

Controleer de som voordat je levert. Sluiten ze echt niet aan, zeg dan waarom:

```
Omzet per vestiging telt op tot € 41.900. De totale omzet is € 43.200.
Het verschil van € 1.300 zijn facturen zonder vestiging.
```

Het verschil benoemen wekt meer vertrouwen dan het verstoppen.

---

## Valkuil: opnieuw ondervragen over een opgeslagen rapport

**Waarom het ertoe doet:** de hele belofte van deze skill is "één keer beschrijven". Elke maand dezelfde vijf vragen stellen breekt die belofte, en de ondernemer stopt ermee.

### Fout

```
Ondernemer: "Draai het maandagrapport."
Claude: "Goed, welke cijfers wil je, en over welke periode?"
```

### Goed

```
Ondernemer: "Draai het maandagrapport."
Claude: [leest saved_reports.md, vindt het, draait het]
        "Maandagpakket, week 30..."
```

Lees altijd eerst `saved_reports.md`.

---

## Valkuil: een aannemelijk getal ingevuld voor een ontbrekend

**Waarom het ertoe doet:** dit is de ernstigste fout in deze skill. Een rapport is een document waarop ondernemers handelen en dat ze doorsturen. Een verzonnen getal dat redelijk lijkt, kan door meerdere handen gaan voordat iemand het ziet.

### Fout

```
Loonkosten: ongeveer 30% van de omzet
```

Waar komt dat vandaan? Nergens. De loonkostenrekeningen kwamen niet terug.

### Goed

```
Loonkosten: n.v.t. (loonkostenrekeningen deze run niet beschikbaar uit de administratie)
```

Nooit schatten, nooit afronden naar een gok, nooit stil het getal van de vorige periode doortrekken (`../../../shared/absent-is-not-zero.md`).

---

## Valkuil: beginnen met de tabel

**Waarom het ertoe doet:** ondernemers vroegen om een rapport omdat ze een beslissing willen nemen. Een muur van getallen geeft de analyse terug aan hen, en dat was nu juist het werk dat ze wilden uitbesteden.

### Fout

Open met een tabel van 40 rijen, met een samenvatting eronder.

### Goed

Open met de ene zin die ertoe doet, drie kerncijfers en drie bevindingen. De rest gaat in de werkmap.
