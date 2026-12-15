> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0). Was `quickbooks-report-traps.md`.

# Valkuilen bij boekhoudpakketten

**Geldt voor elke boekhoudkoppeling:** Digibloq, Moneybird, Xero en Zoho
Books, en ook e-Boekhouden en Exact Online als die via `build-connector` of een
export binnenkomen. Dit is een lijst met valkuilen, geen voorkeur voor of tegen
een pakket (`connector-neutrality.md`).

**Herkomst en status.** De zeven valkuilen hieronder zijn in de Engelse bron
gemeten op één Amerikaans pakket (QuickBooks). Ze zijn voor deze plugin
**nog niet nagemeten** op Moneybird, e-Boekhouden, Exact Online of Digibloq.
De voorbeeldbedragen zijn uit die metingen omgezet naar euro om de vorm te
laten zien. Behandel elke valkuil daarom als een controle die je uitvoert, niet
als een bekende fout van jouw pakket. Vind je een valkuil die bij een pakket
echt optreedt, zet hem dan onder "Vastgesteld per pakket" onderaan, met datum.

Het thema: **een gemaksantwoord van een boekhoudtool (een samenvattingsobject,
een gereedheidsvlag) is niet te vertrouwen als de regels iets anders zeggen.
Tel de regels zelf op, en geloof de aanroep die regels teruggaf.**

Elke skill die rapporten, ouderdomsanalyses of salarisgegevens uit een
boekhoudpakket leest, past elke regel hieronder toe.

---

## Valkuil 1: een beperkte opvraging meldt haar deel als het geheel

Ouderdomsanalyses moeten vaak worden beperkt (top N, een filter), anders past
het antwoord niet. Maar een samenvatting bij een beperkte opvraging kan zijn
berekend over **alleen de regels die terugkwamen**, zonder dat erbij staat dat
het een deel is.

Zo zag het eruit in de bron, zelfde administratie, zelfde dag:

| Opvraging | Totaal debiteuren volgens samenvatting | Klanten | Ouder dan 90 dagen |
|---|---|---|---|
| top 10 | € 25.907,38 | 10 | € 0 |
| zonder beperking | € 37.054,65 | 20 | € 467,00 |

De top-10-opvraging zat 30% te laag en meldde de oudste categorie als leeg. De
enige echt slechte vordering, precies de klant die de skill moet vinden,
verdween zonder melding.

**De regel.** Een beperkte opvraging beantwoordt "wie zijn de grootste
achterblijvers", nooit "wat is het totaal". Heeft een skill zowel een
rangschikking als een echt totaal nodig, dan doet hij twee opvragingen:

1. Een beperkte opvraging voor de namen en de volgorde.
2. Een aparte voor het totaal: de regel Debiteuren of Crediteuren op de balans,
   of een onbeperkte lijst met openstaande posten.

Neem een totaal uit een beperkte opvraging nooit over als totaal van de
administratie. Is alleen de beperkte opvraging beschikbaar, noem het getal dan
"alleen top N" en zeg dat hardop.

## Valkuil 2: de samenvatting van de winst-en-verliesrekening meldt nul kosten

Een winst-en-verliesrekening kan een samenvatting hebben die haar eigen regels
tegenspreekt. In de bron:

- Regels: kosten in totaal `€ 984.590,63`
- Samenvatting: totale kosten `0`, brutowinst gelijk aan de totale omzet,
  brutomarge `100`

Het nettoresultaat klopte wel, omdat het met het echte kostencijfer was
berekend. De fout is dus onzichtbaar tenzij een skill de velden voor kosten,
brutowinst of brutomarge direct leest, en elke skill die dat doet, meldt een
bedrijf zonder kosten met een perfecte marge.

**De regel.** Haal omzet, kosten en kostprijs van de omzet uit de regels van
het rapport of uit een uitsplitsing per maand. Lees een samenvattingsveld
alleen als het klopt met de optelling van de regels.

**Controle voor je een marge publiceert:** een brutomarge van precies 100%, of
een bedrijf met nul kosten tegenover echte omzet, betekent dat deze valkuil is
afgegaan. Reken opnieuw uit de regels in plaats van het te melden.

## Valkuil 3: omzet per klant telt hoofdklanten dubbel

Een overzicht van omzet per klant kan voor een klant met subklanten twee regels
geven: een samenvattingsregel voor de hoofdklant en een aparte totaalregel met
hetzelfde bedrag. De eigen toplijst van het rapport bevat dan beide.

Naïef gelezen verschijnt een klant twee keer in de rangschikking en is elke
concentratieberekening te hoog. Dat telt vooral als concentratie wordt gemeld
aan een bank of aandeelhouder.

**De regel.** Laat regels die als totaal zijn gemarkeerd vallen voordat je
rangschikt, optelt of concentratie berekent.

---

## Valkuil 4: omzet per product negeert de gevraagde periode

In de bron accepteerde een rapport voor omzet per product een begin- en
einddatum en negeerde die vervolgens: het gaf altijd het lopende jaar terug, en
zei dat alleen terloops in een veld `period`.

| Gevraagde periode | Teruggekregen |
|---|---|
| 01-04-2026 t/m 30-06-2026 | € 36.587,65, 22 stuks, periode "dit jaar" |
| 01-01-2026 t/m 31-01-2026 | € 36.587,65, 22 stuks, periode "dit jaar" |

Tot op de cent gelijk. Dat is erger dan een fout totaal, omdat elke
vergelijking erop kapotgaat: vraag dit kwartaal en vorig kwartaal en je krijgt
twee keer hetzelfde, zodat **de groei van elk product precies nul is**.

**De regel.** Controleer bij elk perioderapport of de teruggegeven periode de
gevraagde is (vraag twee verschillende periodes op en vergelijk). Label de
cijfers met wat er echt terugkwam. Heeft een skill productomzet voor een
periode nodig, haal die dan uit een bron die datums respecteert (de
factuurlijst, of de verkoopdata van Shopify voor het online deel) en zeg welke
is gebruikt.

---

## Valkuil 5: productdetail dekt een fractie van de omzet

In de bron gaf het productrapport één product voor € 36.587,65, terwijl de
winst-en-verliesrekening voor hetzelfde kwartaal € 971.794,04 omzet meldde.
**Het productrapport dekte 3,8% van het bedrijf.** De rest was omzet zonder
productdetail: aanbetalingen, memoriaalboekingen, kassaomzet. Het aandeel
"% van de omzet" in het rapport zei toch `100,0%`, omdat het 100% van de
teruggegeven regels bedoelde.

**De regel.** Tel een productuitsplitsing op en vergelijk haar met de omzet
over dezelfde periode voordat je erop redeneert. Dekt ze duidelijk minder,
zeg dan eerst welk deel ze dekt:

> *"Productdetail dekt € 36.588 van de € 971.794 omzet in dit kwartaal,
> ongeveer 4%. Deze rangschikking gaat alleen over de groothandel, niet over
> het hele bedrijf."*

---

## Valkuil 6: de crediteurensamenvatting verrekent creditnota's in de kolommen

Een samenvatting van de ouderdomsanalyse crediteuren kan creditnota's,
teveel betaalde bedragen en retouren van een leverancier binnen de kolommen
verrekenen in plaats van ze apart te tonen. Een leverancier met een groot
tegoed trekt dan een hele kolom negatief, en het totaal achterstallig gaat mee.
In de bron leverde dat een achterstallig totaal van **€ -10.976,21** op.

**De regel.** Een samenvatting per leverancier is al verrekend en is dus geen
bron, ook niet voor een rangschikking. Lees voor wat achterstallig is, wat deze
week vervalt en wie het meest tegoed heeft de detaillijst van openstaande
inkoopfacturen en creditnota's, en tel zelf op: facturen op vervaldatum,
creditnota's apart en als tegoed gemeld. Een negatief bedrag in een
samenvatting betekent dat deze valkuil is afgegaan; zeg dat de leverancier een
tegoed heeft in plaats van negatief achterstallig geld te melden.

Dit is de crediteurentegenhanger van de regel "een totaal per leverancier is
een saldo" in `ap-processor`.

---

## Valkuil 7: gereedheid voor salaris spreekt de medewerkerslijst tegen

In de bron gaven twee salaristools uit hetzelfde pakket, in dezelfde minuut,
tegenstrijdige antwoorden: de lijst met medewerkers gaf 50 medewerkers, de
gereedheidscontrole zei "geen medewerkers, niet klaar voor een loonrun".

**De regel.** Lees beide. Neem het aantal medewerkers uit de lijst, want die
gaf regels terug. Bereid nooit een loonrun voor zolang een gereedheidscontrole
"niet klaar" zegt, wat de lijst ook zegt. Noem beide antwoorden in één regel
aan de ondernemer, zodat de tegenstrijdigheid is vastgelegd. In Nederland loopt
de loonrun meestal via een salarispakket of de accountant; deze plugin bereidt
alleen voor.

---

## Ook goed om te weten

**Kostprijs van de omzet kan leeg zijn terwijl er wel kosten zijn.** Kosten die
op een algemene kostenrekening zijn geboekt, komen nooit in de kostprijs van de
omzet terecht, zodat de brutomarge 100% lijkt terwijl het bedrijf duidelijk
kosten heeft. Is de kostprijs 0 en zijn de kosten dat niet, zeg dan dat de
administratie geen kostprijsuitsplitsing heeft in plaats van een marge van
100% te melden.

**Controleer wat een koppeling kan schrijven.** Niet elke koppeling kan
inkoopfacturen, leveranciers of uitgaven aanmaken. Bied nooit aan iets in het
pakket te boeken voordat je in de toollijst van de gekoppelde server hebt
gezien dat die schrijfactie bestaat; anders lees je alleen en zet je het werk
klaar om in te voeren. Een koppeling met Digibloq is in voorbereiding en
wordt in de eerste versie alleen lezen.

**Btw-rapporten zijn ook rapporten.** Dezelfde discipline geldt voor een
btw-overzicht: controleer dat het tijdvak klopt, dat de rubrieken optellen tot
het totaal, en dat verlegde en intracommunautaire bedragen niet ontbreken. De
aangifte zelf doet de ondernemer of de accountant
(`shared/nl-fiscaal-kader.md`).

---

## Vastgesteld per pakket

*Nog niets vastgesteld voor Digibloq, e-Boekhouden, Exact Online of Moneybird.
Voeg hier een regel toe met pakket, tool, wat er gebeurde, wat waar was, en de
datum van de meting.*
