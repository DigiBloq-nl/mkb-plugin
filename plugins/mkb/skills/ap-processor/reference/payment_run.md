> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Betaalrun

Voorstellen wat er betaald wordt, en het goedkeuringsmoment ervoor.

---

## Het goedkeuringsmoment

Geboekte facturen klaarzetten en een betaling voorstellen zijn twee aparte
goedkeuringen met twee aparte vragen.

1. **Boekingsmoment:** "Zal ik 19 facturen, samen € 41.208, als openstaande
   inkoopfacturen klaarzetten in Moneybird?"
2. **Betaalmoment:** "Deze 11 facturen betalen, € 22.140 van de
   bedrijfsrekening op donderdag?"

Die twee samenvoegen is het ergste wat deze skill kan doen. Een ondernemer die
ja zegt tegen de boekhouding, heeft geen ja gezegd tegen geld dat de deur
uitgaat. Vraag het altijd twee keer, ook als de ondernemer zegt "regel het
maar". Zegt hij dat, leg dan één keer uit waarom de tweede vraag toch komt.

**Noem het totaal vóór de vraag, niet erna.** Het bedrag is waar de
ondernemer echt over beslist.

---

## Het voorstel opbouwen

Zet de facturen in deze volgorde in de run:

1. **Al te laat**: alles wat vervallen is, met hoe laat en of de relatie
   risico loopt
2. **Korting voor snelle betaling die de moeite waard is**: 2% korting bij
   betaling binnen 10 dagen op een factuur van € 10.000 is € 200 voor 20 dagen
   eerder betalen. Toon de waarde in euro, niet de afkorting van de
   voorwaarde
3. **Vervalt binnen de periode van de run**: normaal de komende 7 tot 14
   dagen
4. **Al het andere**: wacht

Automatisch uitsluiten:

- Facturen met onopgeloste afwijkingen
- Facturen met een totaal met lage zekerheid
- Alles wat al met een kaart is betaald of als declaratie is vergoed
- Facturen waarover een geschil loopt

Zeg wat is uitgesloten en waarom. Een stilletjes weggelaten factuur wordt een
te late factuur.

---

## Weten wat er op de rekening staat

Als er gegevens van `cash-flow-snapshot` zijn, laat dan het saldo na de run
zien en of de lonen nog betaald kunnen worden. Zijn die er niet, zeg dat dan
gewoon, in plaats van te suggereren dat de run betaalbaar is.

Zou de voorgestelde run het saldo onder de ondergrens brengen die de ondernemer
heeft opgegeven, zeg dat dan vóór de vraag en bied een kortere versie aan.
Leg altijd uit wat er is tegengehouden: de ondernemer moet weten dat er een
leverancier wacht.

---

## Betaalwijzen

Groepeer per manier waarop de leverancier wordt betaald: SEPA-overboeking,
automatische incasso, kaart of leveranciersportaal. Facturen met een
automatische incasso worden door de leverancier zelf afgeschreven; neem ze op
in het kasbeeld, maar zet er geen overboeking voor klaar. De ondernemer voert
de betaling uit in zijn bank of boekhoudpakket; deze skill zet klaar en stelt
voor.

**Hier wordt nooit een betaling gestart.** Ook als een koppeling het
technisch toelaat, drukt de ondernemer zelf op de knop. Die grens is meer waard
dan de twee minuten die het scheelt.

---

## Gedeeltelijke betalingen en geschillen

Als de ondernemer een deel van een factuur wil betalen:

- Leg vast welk bedrag wordt betaald en welk bedrag wordt vastgehouden
- Stel het bericht aan de leverancier op waarin je de gedeeltelijke betaling
  uitlegt, met het factuurnummer en de precieze regel. Lees eerst het gedeelde
  stemprofiel in `../../../shared/voice-profile.md`
- Houd het bericht vast voor goedkeuring
- Houd het betwiste bedrag zichtbaar in de ouderdomsanalyse, zodat het niet
  ongemerkt veroudert tot een incassozaak

---

## Uitgewerkt voorbeeld

*(Fictieve leveranciers; bedragen alleen om de vorm te laten zien.)*

De donderdagrun van Ruud, voorgesteld:

- 11 facturen, samen € 22.140
- 2 vervallen: Jansen Filters € 1.880 (18 dagen), Groothandel Bakker € 940
  (7 dagen)
- 1 korting mogelijk: Klimaatgroothandel Noord € 6.200 met 2% bij betaling
  binnen 10 dagen, € 124 waard bij betaling vóór vrijdag
- 3 tegengehouden: twee met een aantalverschil, één met een onleesbaar totaal
- Saldo na de run, volgens het kasoverzicht: € 31.400; de lonen van € 18.900
  op de 25e kunnen worden betaald

Gevraagd als: "Dat is € 22.140 op donderdag de deur uit, dan blijft er
€ 31.400 over tegenover € 18.900 aan lonen op de 25e. Klaarzetten?"
