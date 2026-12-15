> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen

De fouten waardoor iemand te weinig krijgt of een periode dubbel wordt betaald. Fouten in de lonen zijn geen boekhoudfouten: ze komen vrijdag op iemands bankrekening terecht.

---

## Valkuil: een ontbrekende uitkloktijd invullen

**Waarom het ertoe doet:** dit is het schadelijkste wat deze skill kan doen. Een ingevulde tijd levert een loonstrook op die er volkomen normaal uitziet, dus niemand controleert hem. Is de gok te laag, dan heeft iemand gratis gewerkt. Is hij te hoog, dan heeft de ondernemer te veel betaald en komt hij er nooit achter.

### Fout

```
Mark, donderdag: 06:40 tot 15:10 (uitkloktijd geschat, zoals gebruikelijk)
8,0 gewone uren
```

### Goed

```
Mark, donderdag 12-03: ingeklokt 06:40, niet uitgeklokt.
Uren onbekend. Die dienst staat hieronder niet in zijn uren.
Hoe lang heeft hij werkelijk gewerkt?
```

---

## Valkuil: pauzes twee keer afgetrokken, of helemaal niet

**Waarom het ertoe doet:** een half uur per dag bij vijf mensen over een maand is meer dan 50 uur. Op een geüploade lijst zie je niet of de lunch er al af is.

### Fout

Aannemen dat de uren op de lijst bruto zijn en elke dag 30 minuten aftrekken.

### Goed

Vraag één keer: "Is de pauze op deze lijst al van de uren af, of moet ik dat doen?" Pas het daarna consequent toe en zet in het overzicht welke kant je op ging.

---

## Valkuil: werkgeverslasten of loonheffing schatten

**Waarom het ertoe doet:** de ondernemer gebruikt het totaal om te beslissen of de lonen betaald kunnen worden. Een schatting als percentage van het bruto ziet er precies uit en kan honderden euro's ernaast zitten, en dat is net de marge die telt als het krap is. Bovendien is het loonberekening, en dat doet de salarisadministratie.

### Fout

```
Werkgeverslasten (geschat 25%)   € 2.460,00
Totaal nodig                     € 12.300,00
```

### Goed

```
Loonkosten deze run   nog niet bekend, de salarisadministratie verloont nog
Vorige periode        € 10.652,00 totaal (uit de administratie, ter vergelijking)
Vraag de salarisadministratie om de loonjournaalpost voordat je de betaling plant.
```

---

## Valkuil: een loonwijziging stil overnemen

**Waarom het ertoe doet:** een gewijzigd uurloon is een loonsverhoging die de ondernemer heeft gegeven, of een invoerfout. Beide komen vaak voor. Er ongevraagd mee verder gaan betaalt in beide gevallen het verkeerde bedrag, en loon corrigeren is ellendig.

### Fout

€ 32,00 uit het overzicht lezen, gebruiken, en niets zeggen.

### Goed

```
Luuk staat deze periode op € 32,00, vorige periode op € 29,50. Bij 40 uur is dat € 100 per week.
Loonsverhoging, of een verkeerde invoer?
```

---

## Valkuil: de meldingen in één keer laten goedkeuren

**Waarom het ertoe doet:** "Drie meldingen, allemaal klein, doorgaan?" krijgt een ja. Elke melding apart gevraagd krijgt een echt antwoord, omdat de ondernemer dan aan één persoon tegelijk denkt.

### Fout

```
3 afwijkingen gevonden. Controleer en bevestig om door te gaan.
```

### Goed

Drie aparte vragen, elk met de persoon, de dag en de omvang, één voor één beantwoord en vastgelegd.

---

## Valkuil: het overzicht zelf naar de salarisadministratie sturen

**Waarom het ertoe doet:** wat bij de salarisadministratie binnenkomt, wordt verloond. Daarna is een correctie een correctieloonstrook, die de medewerker ziet. De stap tussen klaarzetten en versturen is de laatste plek waar een fout gratis te vangen is.

### Fout

Het overzicht naar de salarisadministratie mailen omdat de ondernemer "ja" zei tegen de uren.

### Goed

Zet de mail klaar als concept, zeg de ondernemer dat hij klaarstaat, en laat hem versturen. Zeg waarom: het is de laatste gratis kans om iets te zien.

Dezelfde regel geldt voor elk pakket dat later via `build-connector` wordt gekoppeld. Schrijfrechten in een salarispakket zijn geen toestemming om een loonrun te starten.

---

## Valkuil: een periode over de maandgrens

**Waarom het ertoe doet:** een periode die op de 31e eindigt met betaling op de 4e ligt in twee maanden. Verkeerd gekozen en de loonkosten van de maand zijn te laag, of de betaling valt in de verkeerde periode.

### Fout

De hele boeking op de einddatum van de periode zetten omdat het werk toen is gedaan.

### Goed

Vraag één keer of de ondernemer lonen toerekent aan de maand. Zet de betaling op de betaaldatum. Rekent hij toe, splits dan de loonkosten; doet hij dat niet, verzin dan geen overlopende posten in een administratie die ze nooit had.

---

## Valkuil: iemand betalen die niet in het personeelsbestand staat

**Waarom het ertoe doet:** een naam op een urenstaat zonder indiensttreding is een nieuwe medewerker die niemand heeft aangemeld, of een fout. Eerst betalen en later uitzoeken geeft problemen met de loonaangifte en met de vraag of iemand in loondienst of zzp'er is.

### Fout

Nieuwe naam op de lijst, uren zien er normaal uit, meenemen.

### Goed

```
"D. Amrani" staat op de lijst met 22 uur. Er is geen indiensttreding bekend.
Nieuwe leerling, of een naam die bij iemand anders hoort?
```

---

## Valkuil: uren op projecten verdelen met een verzonnen opslag

**Waarom het ertoe doet:** elke projectmarge in het bedrijf neemt dat getal over. Een geschatte opslag van 22% maakt ze allemaal fout in dezelfde richting, en dat is de lastigste soort fout om te zien.

### Fout

Een standaardopslag toepassen zodat de projectkosten compleet lijken.

### Goed

Verdeel het kale brutoloon, zeg dat erbij, en vraag de ondernemer één keer naar zijn integrale kostprijs per uur. Onthoud die daarna.
