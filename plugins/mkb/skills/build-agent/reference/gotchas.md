> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen

Manieren waarop een skill ontstaat die niemand gebruikt, of een die zonder toezicht schade doet.

---

## Valkuil: opnieuw ondervragen over een taak die net is doorlopen

**Waarom het ertoe doet:** de ondernemer heeft twintig minuten met je aan de taak gewerkt. Beginnen met "vertel eens over je werkwijze" zegt dat er niet is opgelet.

### Fout

```
Ondernemer: "Dat ging goed. Kun je onthouden hoe dit moet?"
Claude: "Zeker! Laten we beginnen met je werkwijze begrijpen. Welke systemen
        gebruik je voor provisiegegevens?"
```

### Goed

```
Claude: "Zo zie ik het: [de volgorde, de regels uit de correcties]. Klopt dat?"
```

Het gesprek is de specificatie. De correcties zijn de bedrijfsregels.

---

## Valkuil: het voorbeeld vastleggen

**Waarom het ertoe doet:** een skill die rond vorige dinsdag is gebouwd, werkt precies één keer. De ondernemer draait hem volgende maand, krijgt onzin en opent hem nooit meer.

### Fout

```
Haal het provisiebestand van Verzekeraar De Vries voor juni op en leg het naast
de 34 geboekte polissen.
```

### Goed

```
Haal het provisiebestand van de verzekeraar voor de huidige maand uit de mail
met het overzicht. Leg elke regel naast de polissen die voor die periode in het
CRM zijn geboekt.
```

Vast: de volgorde, de bronnen, de regels. Verandert: de maand, de verzekeraar, de aantallen.

---

## Valkuil: bij elke stap een goedkeuringsmoment

**Waarom het ertoe doet:** een skill die negen keer vraagt, is langzamer dan de taak met de hand doen. De ondernemer draait hem niet meer en kan niet uitleggen waarom.

### Fout

Goedkeuring voor het ophalen van het bestand, voor het naast elkaar leggen, voor het melden, voor het opstellen, voor elke mail.

### Goed

Zet een goedkeuringsmoment bij het versturen en bij de dubbelzinnige oordelen. Laat lezen, naast elkaar leggen, rekenen en opstellen lopen:

```
6 mails om na te vragen, één per verzekeraar, € 2.340 aan verschillen, vanaf
jouw adres. Versturen?
```

Eén goedkeuringsmoment, op het moment dat het ertoe doet.

---

## Valkuil: een vaag goedkeuringsmoment

**Waarom het ertoe doet:** "Klaar om door te gaan?" vraagt de ondernemer iets onzichtbaars goed te keuren. De eerste keer dat het misgaat, verliest elk goedkeuringsmoment in de plugin zijn geloofwaardigheid.

### Fout

```
Ik heb de mails klaargezet. Klaar om door te gaan?
```

### Goed

Noem het aantal, de ontvangers, de bedragen en het account waarvandaan het verstuurd wordt. Toestemming is alleen iets waard als hij geïnformeerd is.

---

## Valkuil: de testrun overslaan

**Waarom het ertoe doet:** een ondernemer die de skill geen bekende goede uitkomst heeft zien herhalen, controleert de uitvoer elke keer met de hand. Dat bespaart niets, en op een gegeven moment draait hij hem niet meer.

### Fout

Bouwen, aanmelden, zeggen dat hij klaar is.

### Goed

Draai hem op het geval dat de ondernemer net doorliep, en laat beide zien:

```
Gedraaid op het bestand van juni, hetzelfde dat je net met de hand deed.

Dezelfde 6 verschillen gevonden, dezelfde bedragen. Hij meldde ook een 7e van
€ 61 in het bestand van Verzekeraar Het Anker, die jij oversloeg. Was dat
bewust, of moet dat bij de regels?
```

Met die laatste vraag krijgt de skill een regel die hij nog miste.

---

## Valkuil: algemene bedrijfstaal

**Waarom het ertoe doet:** een skill in woorden die de ondernemer niet gebruikt, voelt alsof hij van iemand anders is. Hij vertrouwt hem niet om zonder toezicht te draaien, en daar ging het juist om.

### Fout

```
Stem afwijkingen in de opbrengstverantwoording af met geboekte verplichtingen.
```

### Goed

```
Leg het bestand van de verzekeraar naast wat geboekt is en meld alles wat meer
dan € 5 afwijkt.
```

---

## Valkuil: een gedeelde skill die verstuurt

**Waarom het ertoe doet:** een skill die klanten mailt en wordt gedraaid door iemand die hem niet heeft gebouwd en zijn aannames niet kent, is een echt gevaar. De ondernemer die hem deelt, denkt daar niet aan.

### Fout

```
Gedeeld met je team.
```

### Goed

```
Ik deel dit met Sanne en Mehmet. Goed om te weten: hij verstuurt mail vanaf
het adres van wie hem draait, en hij gaat uit van jouw regel om alles onder
€ 50 over te slaan.

Ik raad aan hem voor hen op alleen concepten te zetten: zij kijken na en
versturen, in plaats van dat het automatisch de deur uit gaat. Jij beslist.
```

---

## Valkuil: een skill bouwen die al bestaat

**Waarom het ertoe doet:** een dubbele skill maakt de router rommelig, concurreert om dezelfde startzinnen met de meegeleverde skill en wordt door niemand onderhouden.

### Fout

"Onbetaalde facturen nagaan" helemaal opnieuw bouwen.

### Goed

```
Dit lijkt veel op wat `invoice-chase` al doet. Zal ik eerst kijken of die jouw
geval dekt voordat we iets nieuws bouwen?
```

---

## Valkuil: één skill die eigenlijk vier is

**Waarom het ertoe doet:** een skill die een hele maandafsluiting dekt, gaat mis op manieren die lastig te isoleren zijn, en een skill die de ondernemer niet kan doorgronden, laat hij liggen.

### Fout

"Automatiseer mijn maandafsluiting" als één skill aannemen.

### Goed

Benoem de opsplitsing en begin met het zwaarste deel:

```
Dat zijn drie dingen: aansluiten, de gaten nagaan en de samenvatting schrijven.
Zullen we met het aansluiten beginnen? Dat kost het meeste tijd, en de rest
wordt makkelijker zodra dat er is.
```

---

## Valkuil: geen terugvalroute

**Waarom het ertoe doet:** een skill die een koppeling vereist waar de ondernemer de toegang toe kan verliezen, gaat stil kapot. Deze doelgroep wisselt voortdurend van tools.

### Fout

De skill gaat ervan uit dat de koppeling met het portaal van de verzekeraar bestaat.

### Goed

```
Er is geen koppeling met het portaal van je verzekeraar. Stuur me het
maandoverzicht door en ik doe de rest: dezelfde uitkomst, één stap extra.
```
