> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen

De fouten waardoor een bestseller opraakt of geld in een pallet verdwijnt. Voorraadfouten zijn traag en duur: ze worden zichtbaar als een gemiste verkoop of een schap waar twee jaar niemand aankomt. Getallen en namen zijn verzonnen; bedragen exclusief btw.

---

## Valkuil: een periode zonder voorraad tellen als nul vraag

**Waarom het telt:** dit is de schadelijkste fout van de hele skill, en hij versterkt zichzelf. Het artikel raakte op omdat het verkoopt. De dagen zonder verkoop trekken de snelheid omlaag. De volgende bestelling is kleiner. Het raakt sneller op. Enzovoort.

### Fout

```
Paneelfilter F7: 12 stuks verkocht in 28 dagen = 0,43 per dag. Langzame loper, niet bijbestellen.
```
(het schap was 20 van die 28 dagen leeg)

### Goed

```
Paneelfilter F7: 12 stuks in de 8 dagen dat hij echt op voorraad was = 1,5 per dag.
20 van de laatste 28 dagen niet op voorraad: dat is onderdrukte vraag, geen trage verkoop.
Gepland op 1,5 per dag.
```

---

## Valkuil: bestellen op een piek van één week

**Waarom het telt:** één grote bestelling laat een gewoon artikel precies zeven dagen lijken op een hardloper. 60 dagen voorraad op dat getal is een pallet die de ondernemer betaalde en een jaar lang ziet staan.

### Fout

Snelheid 7 dagen 5,8 per dag tegenover 28 dagen 0,4 per dag. 60 dagen bestellen op 5,8 per dag.

### Goed

```
De 7-dagensnelheid is 14x de 28-dagensnelheid. In de bestellingen: één verkoop van 40 stuks
op de 9e. Dat is een klus, geen trend. Berekend op de 28-dagensnelheid, met een notitie
voor als die klant terugkomt.
```

---

## Valkuil: bijbestellen voorstellen voor een artikel zonder verkoop

**Waarom het telt:** geen verkoop in 28 dagen betekent stoppen met kopen. Een bestelpunt dat jaren geleden in het systeem is gezet, zegt vrolijk iets anders, en het volgen maakt van werkkapitaal schapversiering.

### Fout

Het bestelpunt in het systeem zegt 24, voorraad is 6, dus bestel 18.

### Goed

```
Nul stuks verkocht in 28 dagen. Het opgeslagen bestelpunt zegt 24: dat is verouderd.
Niet bijbestellen. Zes stuks, € 340 vastgezet. Het waard om op te ruimen.
```

---

## Valkuil: vergeten wat al besteld is

**Waarom het telt:** twee bestellingen voor hetzelfde artikel met drie weken ertussen is de klassieke dubbele inkoop, en het gebeurt meestal vlak na een schrikmoment, als de ondernemer net goed oplet.

### Fout

Voorraad 38, doel 258, bestel 240.

### Goed

```
Voorraad 38, 160 al onderweg van de bestelling van 02-03, doel 258 in totaal.
Blijft over: 60. Dat is 2 dozen van 40, dus 80 stuks. Klopt dat aantal onderweg niet,
zeg het, dan verandert dit.
```

---

## Valkuil: een voorraadtelling zonder datum

**Waarom het telt:** alles daarna is voorraad gedeeld door snelheid. Een telling van twee weken oud bij een snelle loper levert een datum op waarop het op is die al voorbij is.

### Fout

De geüploade telling aannemen zoals hij is en vanaf vandaag rekenen.

### Goed

Vraag wanneer er geteld is. Is de telling van de 1e en is het vandaag de 15e, trek dan twee weken verkoop af of vraag om een nieuwe telling van de snelle lopers, en zeg welke van de twee je deed.

---

## Valkuil: seizoensinvloed verzonnen uit een halve geschiedenis

**Waarom het telt:** een factor uit negen maanden ziet er precies zo uit als een uit drie jaar. Er wordt echte voorraad mee gekocht, en later weet niemand meer welke soort het was.

### Fout

```
Factor juni: 1,6x (berekend)
```
(uit 120 dagen gegevens waar geen juni in zit)

### Goed

```
120 dagen geschiedenis, daar zit geen juni in, dus ik kan geen seizoen berekenen.
Jij weet dit beter dan de gegevens. Hoeveel drukker is juni ongeveer?
```

---

## Valkuil: snelheid op productniveau in plaats van per variant

**Waarom het telt:** een product dat in de ene maat goed verkoopt en in de andere nooit, ziet er bij elkaar opgeteld gezond uit. De goede maat raakt op terwijl de slechte zich ophoopt, en het getal op productniveau laat geen van beide zien.

### Fout

Filter 592 x 592: 4,1 per dag, 38 op voorraad, gezond.

### Goed

Splits per variant. De vlakke uitvoering is over vier dagen op; de zakkenfilter heeft voor negen maanden voorraad. Twee verschillende problemen, één productlijn.

---

## Valkuil: stuks melden zonder euro's

**Waarom het telt:** ondernemers beslissen over geld. "Bestel 240 filters" is geen beslissing die ze kunnen nemen; "€ 888" wel.

### Fout

Een inkooplijst met aantallen en geen kolom met bedragen.

### Goed

Elke regel met een bedrag, elke leverancier met een subtotaal, en het totaal genoemd vóór de goedkeuringsvraag.

---

## Valkuil: een vervangend artikel van de leverancier stilletjes accepteren

**Waarom het telt:** een ander artikelnummer wordt bij een klant ingebouwd. Dat is de keuze van de ondernemer en soms een garantievraag, nooit een detail van de levering.

### Fout

De leverancier stuurt een vergelijkbare condensator, de bestelling wordt aangepast, niemand zegt iets.

### Goed

Meld het vervangende artikel, beide artikelnummers, en het effect op de voorraad als de ondernemer het weigert. Laat de ondernemer dan beslissen.
