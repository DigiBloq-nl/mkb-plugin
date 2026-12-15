> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Verkoopsnelheid en bestelhoeveelheid

De berekening, en het oordeel eromheen. Getallen en namen in de voorbeelden zijn verzonnen; bedragen exclusief btw.

---

## De twee periodes

**Snelheid over 7 dagen** = stuks verkocht in de laatste 7 dagen ÷ 7
**Snelheid over 28 dagen** = stuks verkocht in de laatste 28 dagen ÷ 28

Beide, altijd, voor elk artikel. Het gaat er niet om er een te kiezen; het verschil ertussen vertelt je iets.

| Patroon | Lezing | Actie |
|---|---|---|
| 7 dagen ≈ 28 dagen | Stabiel | Plan op de 28-dagensnelheid. Makkelijk |
| 7 dagen veel hoger | In opkomst, of één grote bestelling | Bekijk de bestellingen voordat je het gelooft |
| 7 dagen veel lager | Koelt af, of halverwege de week op | Kijk of er de hele week voorraad was |
| 7 dagen nul, 28 dagen positief | Gestopt met verkopen, of op | Kijk naar de voorraadgeschiedenis voordat je het dood verklaart |

**Verschillen de twee meer dan 50%, bekijk dan de onderliggende bestellingen voordat je iets voorstelt.** Eén zakelijke bestelling van 40 stuks laat een langzaam artikel precies één week lijken op een bestseller, en daarop bestellen is hoe een pallet wordt gekocht.

---

## Op welke snelheid je plant

Twee verschillende getallen, en ze mogen niet door elkaar lopen:

- **`stockout_velocity`** = de **hoogste** van de 7- en 28-dagensnelheid. Gebruikt voor dagen voorraad en de datum waarop het op is.
- **`sizing_velocity`** = de **28-dagensnelheid**. Gebruikt voor de bestelhoeveelheid.

Die ongelijkheid is bewust:

- De datum waarop het op is, moet pessimistisch zijn. Te vroeg kost een beetje opslag. Te laat kost de verkoop en soms de klant.
- Bestelhoeveelheden moeten nuchter zijn. 60 dagen voorraad baseren op een piek van één week is hoe geld wordt begraven.

Zeg welke snelheid in welk getal ging. Een ondernemer die ziet "op met 5,8 per dag, besteld op 4,1 per dag" kan elk van beide in seconden aanpassen. Gebruik nooit één woord ("plansnelheid") voor allebei, want de twee getallen verschillen juist bij de artikelen die er het meest toe doen.

---

## Verstoringen eruit halen

**Periodes zonder voorraad.** Dagen zonder voorraad zijn geen dagen zonder vraag. Haal ze uit de noemer: snelheid is verkochte stuks ÷ dagen dat het artikel echt beschikbaar was. Doe je dat niet, dan bestel je precies de artikelen die steeds op raken voor altijd te weinig.

**Grote of zakelijke bestellingen.** Eén bestelling die ver buiten de gewone omvang valt, vertekent de periode waarin ze valt. Herken haar, meld haar, en geef beide getallen: met en zonder.

**Retouren.** Trek ze af in de periode waarin ze werden verkocht, niet in de periode waarin ze terugkwamen.

**Acties.** Een periode met korting is geen basis. Zijn er actiegegevens, markeer die periodes. Zijn die er niet en noemt de ondernemer een uitverkoop, vraag dan.

**Nieuwe artikelen.** Een artikel met minder dan 28 dagen geschiedenis heeft geen betrouwbare 28-dagensnelheid. Zeg per artikel "te weinig geschiedenis" in plaats van een week naar een jaar op te schalen.

---

## Dagen voorraad en het bestelbesluit

```
days_of_cover = (stock_on_hand + units_on_order) ÷ stockout_velocity
```

Wat onderweg is, telt mee. Een artikel met 4 dagen op het schap en een pallet die donderdag binnenkomt, raakt niet op het punt van opraken, en het als urgent melden leert de ondernemer de urgente lijst te negeren.

**Een snelheid van nul heeft geen dagen voorraad.** Delen door nul levert een fout of een absurd getal op, en hoe dan ook hoort het artikel niet op deze ladder: er verkoopt niets, dus er raakt niets op. Sla de berekening over en zet het direct op de lijst met langzame lopers, met het geld dat erin vastzit. De enige uitzondering is een seizoen dat de ondernemer heeft genoemd; zie hieronder.

Vergelijk met de levertijd plus een veiligheidsmarge. De standaardmarge is 7 dagen, of de helft van de levertijd, wat het grootst is: lange levertijden hebben naar verhouding meer ruimte nodig. **Maximaal 30 dagen.**

```
buffer = min(30, max(7, lead_time_days ÷ 2))
```

Het maximum telt bij trage import. Een levertijd van 120 dagen zou anders een marge van 60 dagen opleveren, wat een bestelling voor 60 dagen stilletjes maakt tot een voor 150 dagen en een kwart van het jaargeld in een container stopt. Boven de 30 dagen is het goede antwoord vaker bestellen, niet meer bestellen.

| Situatie | Status | Formulering |
|---|---|---|
| voorraad < levertijd | Te laat | "Raakt op voordat een bestelling binnen kan zijn. Nu bestellen maakt het gat kleiner, niet dicht" |
| voorraad < levertijd + marge | Nu bestellen | "X dagen voorraad, Y dagen levertijd. Deze week" |
| voorraad < 45 dagen | Binnenkort bestellen | "Nu goed, zet het in de volgende ronde" |
| voorraad 45 tot 120 dagen | Goed | Niets doen |
| voorraad > 120 dagen | Te veel voorraad | Niet bijbestellen. Zie de lijst met langzame lopers |

### De ene uitzondering bij een snelheid van nul

Een terrasheater verkoopt niets in februari, en dat is geen incourante voorraad: het is februari. Heeft de ondernemer een seizoen genoemd voor een artikel of categorie, dan komt een artikel zonder verkoop binnen dat seizoen niet op de lijst met langzame lopers om op te ruimen.

Het komt op een **volglijst met datum**: het artikel, de datum waarop volgens de ondernemer het seizoen begint, en de datum waarop het besluit moet vallen, dus het begin van het seizoen min de levertijd.

```
Terrasheater, 2 kW              SKU TH-2000
  Snelheid       0 per dag (28d). Ruud zegt dat het seizoen rond 15-05 begint
  Voorraad       4 stuks
  Beslissen op   10-04: levertijd 35 dagen vóór het begin van het seizoen
  Status         VOLGEN, geen langzame loper
```

Twee regels houden dit eerlijk. **De ondernemer noemt het seizoen; het wordt nooit afgeleid** uit een rustige maand of uit hoe een artikel klinkt. En **de volgregel heeft een datum**, want een "seizoensartikel, later kijken" zonder datum is hoe een bedrijf de eerste warme week helemaal mist. Komt de beslisdatum zonder verkoopgeschiedenis, vraag het dan; bepaal geen bestelling op een seizoen dat nog niet is begonnen.

---

## Bestelhoeveelheid

Berekend op de 28-dagensnelheid, nooit op de hete.

```
target    = (60 + lead_time_days) × sizing_velocity
order_qty = target − stock_on_hand − units_on_order
```

Het doel dekt 60 dagen verkoop **plus** de levertijd, want de voorraad moet meegaan vanaf de dag dat hij binnenkomt tot de volgende bestelling binnenkomt. Precies 60 dagen nemen betekent dat je elke ronde de lengte van de levertijd tekortkomt.

Pas dan aan:

- Rond **naar boven** af op de verpakkingseenheid, tenzij dat boven 90 dagen voorraad op de bestelsnelheid uitkomt; rond dan naar beneden af en zeg dat
- Houd rekening met de minimale bestelhoeveelheid, zie hieronder
- Geef nooit een negatief aantal. Onder nul betekent dat er al genoeg is; dat artikel gaat op de lijst zonder actie
- **Trek altijd af wat al besteld is.** Is onbekend wat onderweg is, zeg dan dat het getal ervan uitgaat dat er niets onderweg is

### Minimale bestelhoeveelheid

**Een minimum geldt bijna altijd voor de hele bestelling bij een leverancier, niet per regel.** Leveranciers hanteren een minimumbedrag of minimum aantal per zending. Toets eerst het totaal: drie artikelen die elk te weinig zijn, halen het misschien samen, en één regel opblazen om een zendingsminimum te halen bestelt voorraad die niemand nodig heeft.

Komt de bestelling nog steeds tekort en levert de leverancier niet, dan heeft de ondernemer een echte beslissing, dus geef de echte getallen in plaats van de bestelling stilletjes op te vullen:

```
Het minimum van Groothandel Van Dijk is € 1.000. De bestelling zoals berekend komt op € 888.
Het minimum halen betekent één doos extra: 40 filters, € 148, ongeveer 10 dagen
extra voorraad bij 4,1 per dag.
De extra doos bestellen, de bestelling aanhouden tot het volgende artikel aan de
beurt is, of verdelen over twee leveranciers?
```

Extra stuks, extra euro's en extra dagen: alle drie, elke keer. Daarna beslist de ondernemer. **Rond een bestelling nooit stilletjes op naar het minimum van een leverancier.**

---

## Elke regel laat het werk zien

```
Paneelfilter F7, 592 x 592 mm    SKU FLT-592
  Snelheid      4,1 per dag (28d), 5,8 per dag (7d): loopt hard
  Voorraad      38 stuks, niets onderweg
  Op            6,6 dagen voorraad bij 5,8 per dag (38 ÷ 5,8)
  Levertijd     3 dagen (Groothandel Van Dijk) + 7 dagen marge
  Status        NU BESTELLEN
  Berekend op   4,1 per dag, de 28-dagensnelheid: de piek van 7 dagen is een week oud
  Doel          258 stuks: 63 dagen (60 + 3 levertijd) × 4,1
  Bestellen     240 stuks (258 − 38 voorraad = 220, naar boven afgerond op 6 dozen van 40)
  Bedrag        € 888 bij € 3,70 per stuk
```

Twee verschillende snelheden in één blok, elk benoemd. Het artikel raakt op bij de snelle snelheid, omdat te laat de verkoop kost; het wordt besteld op de langzame, omdat een piek van één week geen reden is om een pallet te kopen. Denkt de ondernemer dat de piek echt is, dan zegt die dat en wordt de bestelling in één stap aangepast.

De controle op het afronden: 38 op voorraad plus 240 besteld is 278 stuks, ongeveer 68 dagen bij 4,1 per dag. Onder het plafond van 90 dagen, dus naar boven afronden op een hele doos is goed. Was het boven 90 dagen uitgekomen, dan zakt de bestelling naar 5 dozen en zegt de regel waarom.

De ondernemer keurt dit in tien seconden goed omdat de redenering zichtbaar is. Een kaal "bestel 240" wordt elke keer met de hand overgedaan.
