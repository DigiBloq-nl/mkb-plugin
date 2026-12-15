> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Ontbrekend is geen nul

De meest voorkomende manier waarop deze skills een zelfverzekerd fout antwoord
geven.

Elk voorbeeld hieronder komt van een echte koppeling, niet van testdata, en de
oorzaak zit in de opzet: **testdata is per definitie compleet, echte data zit
vol gaten.** Een gat leest als goed nieuws, tenzij de skill te horen krijgt dat
het anders is.

---

## Hoe het eruitziet

Een veld komt leeg, nul, afgekapt of niet bijgehouden terug. De skill leest dat
als een feit over het bedrijf in plaats van een feit over de data. Wat eruit
komt is netjes, zeker van zichzelf en fout, en wel in de richting die het
probleem verbergt. Dat is de slechtste richting, want niets lijkt controle
nodig te hebben.

| Wat de data deed | Wat de skill concludeerde | Wat waar was |
|---|---|---|
| Ouderdomsanalyse afgekapt op top 10 | Debiteuren in totaal € 25.907 | € 37.055, en de enige vordering van 91 dagen ontbrak |
| Samenvatting winst-en-verlies liet kosten weg | Nul kosten, 100% brutomarge | € 984.591 aan kosten in de regels eronder |
| Antwoorddatum in de toekomst | De warmste lead in de pijplijn | Kapot record, helemaal geen recent contact |
| Geen activiteitsdatum bij een deal | Deal is vers, pijplijn is schoon | Nooit door iemand aangeraakt |
| Zoeken op label-ID gaf niets | Geen leads in de inbox | 201 echte aanvragen onder dat label |
| Voorraadbeheer uit voor een variant | Product dat niemand koopt, nooit bijbestellen | De best verkochte koffie van het assortiment |
| Vier oudere loonruns niet verwerkt | Eén loonrun te gaan | Vier periodes waarin niemand betaald is |
| Omzetveld gaf `0.0` | Bedrijf verdient niets | De dataleverancier heeft er geen cijfer voor |
| Saldo betaalprovider `available: 0` | Geen geld bij deze provider | € 3.071 onderweg, binnen twee dagen op de rekening |

Negen gevallen, negen verschillende koppelingen, één fout.

---

## De regel

**Vraag je voor elk getal af: wat zou het zo laten lijken als het bedrijf
gezond is, en wat als de data kapot is? Kun je die twee niet uit elkaar houden,
zeg dat dan in plaats van er een te kiezen.**

Concreet, in volgorde van hoe vaak het misgaat:

1. **Een beperkte of gepagineerde opvraging beschrijft haar eigen stuk, nooit
   het geheel.** Totalen komen uit een onbeperkte bron (een balansregel, een
   volledige telling) of worden als gedeeltelijk gemarkeerd. Presenteer een
   top-N-overzicht nooit als totaal van de administratie.

2. **Een samenvatting is een gemak, geen bron.** Als een antwoord zowel een
   samenvatting als de onderliggende regels geeft, tel dan de regels op.
   Meerdere koppelingen leveren samenvattingen die hun eigen regels
   tegenspreken.

3. **Nul en ontbrekend zijn verschillende feiten, en de meeste API's halen ze
   door elkaar.** Een omzet van `0.0`, een lege datum, een telling `null`:
   beslis wat aannemelijk is. Een bedrijf zonder omzet is zeldzaam; een
   dataleverancier zonder cijfer komt vaak voor. Is nul onaannemelijk, lees het
   dan als onbekend en zeg onbekend.

4. **Leeg is niet vers.** Een record zonder activiteitsdatum is nooit
   aangeraakt, en dat is het slechtste geval, niet het gezondste. Datumfilters
   laten lege velden stilzwijgend weg, zodat juist de records met de meeste
   problemen uit de lijst vallen die is gemaakt om ze te vinden. Zet
   ontbrekend boven de oudste datum en noem het anders.

5. **Een datum na vandaag is kapot.** Een score op recentheid leest hem als
   zo recent mogelijk, waardoor slechte records bovenaan komen. Vergelijk elke
   datum met vandaag voordat je scoort, en behandel alles in de toekomst als
   leeg.

6. **Een leeg resultaat en een mislukte opvraging zien er hetzelfde uit.**
   Controleer voordat je "niets" meldt: als een zoekopdracht op label nul
   geeft maar het label zegt berichten te hebben, klopt de opvraging niet, niet
   de mailbox. "Geen resultaten" is een uitspraak over het bedrijf en verdient
   dezelfde kritische blik als elke andere.

7. **Twee tellingen die elkaar tegenspreken zijn een bevinding, geen
   afrondingsverschil.** Als twee bronnen hetzelfde beschrijven en een orde van
   grootte verschillen, meet een van beide iets anders. Zeg welke je gebruikte
   en waarom, in plaats van stilletjes te kiezen.

---

## Hoe je het goed zegt

De ondernemer hoeft het mechanisme niet te kennen. Die wil weten welke getallen
te vertrouwen zijn.

> *"In je administratie staat € 37.055 open bij 20 klanten. Eén klant,
> Eetcafé De Kade, is 91 dagen te laat met € 467. Dat is de enige echt oude
> vordering."*

Niet "de debiteuren zijn € 25.907", wat klopte voor het stuk en niet voor het
bedrijf.

> *"Het voorraadrapport van Shopify toont veel minder verkochte stuks dan het
> verkooprapport, dus voorraadbeheer staat waarschijnlijk uit voor de meeste
> varianten. Ik heb de verkoopcijfers gebruikt voor de omloopsnelheid en de
> voorraadcijfers alleen voor wat er op voorraad ligt."*

Eén zin, en de ondernemer weet precies hoeveel vertrouwen het getal verdient.

Als iets echt niet vast te stellen is, zeg dat en stop. **Een benoemd gat is
nuttig. Een verzonnen nul is erger dan zwijgen**, want de ondernemer handelt
ernaar, en deze uitvoer gaat door naar banken, aandeelhouders en accountants.

---

## Voorbeelden per koppeling

De details staan bij de koppeling waar ze bij horen:

- `boekhoudpakket-valkuilen.md`: samenvattingen die hun eigen regels
  tegenspreken, afgekapte ouderdomsanalyses
- `gmail-inbox-traps.md`: zoeken op label, automatische mail en inlogcodes
