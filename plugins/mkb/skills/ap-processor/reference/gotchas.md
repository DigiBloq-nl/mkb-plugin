> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen

De fouten waardoor een factuur twee keer wordt betaald, de verkeerde wordt
betaald, of de boeken ongemerkt in de war raken. Aan elk daarvan hangt een
bedrag.

*(Alle namen en bedragen hieronder zijn fictief en laten alleen de vorm zien.)*

---

## Valkuil: een totaal lezen dat niet leesbaar is

**Waarom het ertoe doet:** het uitgelezen totaal gaat door naar de boeking, de
betaalrun en de kasprognose. Een zelfverzekerd fout getal is erger dan een leeg
veld, want niemand controleert een getal dat er goed uitziet.

### Fout

```
Klimaatgroothandel Noord, factuur 40218, totaal € 1.847,00
```
(gelezen van een foto met schittering waarop alleen "1.84" te zien was)

### Goed

```
Klimaatgroothandel Noord, factuur 40218: totaal onleesbaar, schittering over
het bedragblok. Leverancier, datum en inkooporder zijn duidelijk. Stuur me het
bedrag of een betere foto, dan is deze klaar.
```

---

## Valkuil: dezelfde factuur in de mail en op het rekeningoverzicht

**Waarom het ertoe doet:** dubbel betalen is het duurste wat er bij
crediteuren misgaat, en het gebeurt stil. De leverancier belt zelden om te
zeggen dat je te veel hebt betaald.

### Fout

Zet de gemailde pdf klaar als factuur. Zet later de regel van het
rekeningoverzicht klaar als tweede factuur, omdat die een ander kenmerk heeft.
Betaal beide.

### Goed

Vergelijk leverancier plus factuurnummer voordat je iets boekt. Markeer het
paar, noem beide bronnen en laat de ondernemer bevestigen. Een
rekeningoverzicht maakt nooit zelf boekingen.

---

## Valkuil: goedkeuring van de boeking opvatten als goedkeuring om te betalen

**Waarom het ertoe doet:** dit zijn verschillende beslissingen. Een ondernemer
die ermee instemde facturen te verwerken, heeft niet ingestemd met het
overmaken van € 22.000. Als dit één keer misgaat, is het vertrouwen weg waarop
de rest van de plugin draait.

### Fout

```
19 facturen klaargezet en de betaalrun ingepland voor donderdag.
```

### Goed

```
19 facturen klaargezet in Moneybird, € 41.208, allemaal als openstaand.
Apart daarvan: 11 ervan vervallen deze week of geven korting, € 22.140.
Zal ik die betaalrun opbouwen?
```

---

## Valkuil: de terugkerende factuur automatisch betalen

**Waarom het ertoe doet:** herhaling vertelt je de rekening. Ze zegt niets over
of het bedrag deze maand klopt. Prijsverhogingen komen binnen in terugkerende
facturen, en een automatisch goedgekeurde run is waar ze erdoorheen glippen.

### Fout

De factuur van de verzekeraar komt binnen, past bij de leverancier en de
rekening van vorige maand, en gaat zo de run in.

### Goed

Boek hem automatisch, neem hem op in het voorstel, en meld dat hij van
€ 1.410 naar € 1.690 is gegaan: 20% hoger. Misschien heeft de ondernemer
daarmee ingestemd. Vaak niet.

---

## Valkuil: projectkosten gelijk verdelen omdat de verdeling onbekend is

**Waarom het ertoe doet:** een verzonnen toerekening is drie maanden later niet
te onderscheiden van een echte, als de ondernemer probeert te achterhalen
waarom het project Lindelaan verlies maakte.

### Fout

Factuur van € 3.400 van de groothandel, drie projecten open, € 1.133 op elk
geboekt.

### Goed

Boek alles op het meest waarschijnlijke project, markeer het als niet
gesplitst en vraag het. Een gemarkeerde enkele boeking wordt hersteld. Een
nette nepsplitsing nooit.

---

## Valkuil: een kaartbetaling of declaratie klaarzetten als te betalen

**Waarom het ertoe doet:** hij is al betaald. Hem klaarzetten maakt een schuld
die niet bestaat en legt de basis voor een echte dubbele betaling.

### Fout

Kaartgegevens en de factuurmailbox allebei verwerkt in dezelfde lijst met te
betalen posten.

### Goed

Kaartbetalingen en declaraties worden geboekt, niet klaargezet voor betaling.
Houd ze in een aparte groep en zeg dat in de samenvatting.

---

## Valkuil: een uitgesloten factuur stilletjes laten vallen

**Waarom het ertoe doet:** een factuur die om een goede reden is
tegengehouden, heeft nog steeds een leverancier die wacht. Zwijgen maakt van
een zorgvuldige uitsluiting een te late betaling.

### Fout

Een nette run van 11 facturen laten zien. Niets zeggen over de 3 die zijn
tegengehouden.

### Goed

```
3 tegengehouden: Jansen Filters (12 gefactureerd, 8 ontvangen), Van Leeuwen
Gereedschap (geen ontvangstbon), Klimaatgroothandel Noord (totaal onleesbaar).
Geen ervan is al te laat. Voor twee is de leverancier nodig.
```

---

## Valkuil: een leverancier aanmaken uit een slecht gelezen naam

**Waarom het ertoe doet:** "GROOTHANDEL BAKKER VESTIGING 12" als nieuwe
leverancier splitst de geschiedenis die het boeken later automatisch maakt, en
maakt de ouderdomsanalyse van de crediteuren fout.

### Fout

Een nieuwe leverancier voor elk vestigingsnummer en elke schrijfwijze.

### Goed

Zoek eerst op gelijkende namen bij de bestaande leveranciers, stel de match
voor, en maak alleen een nieuwe relatie aan als de ondernemer bevestigt dat
hij echt nieuw is.
