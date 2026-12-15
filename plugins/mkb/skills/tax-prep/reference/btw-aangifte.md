> Nieuw bestand van Pitije (DigiBloq), 2026, in de plugin op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Btw-aangifte voorbereiden: indeling, controles en accountantspakket

Hoort bij `tax-prep`, stap 2 en 3. Algemene regels, tarieven, KOR en termijnen staan in
`../../../shared/nl-fiscaal-kader.md`; dit bestand herhaalt ze niet. Dit is voorbereiding,
geen fiscaal advies.

---

## Indeling naar rubriek

De Nederlandse btw-aangifte deelt omzet en btw in rubrieken in. De indeling hieronder is
de gangbare; **controleer haar tegen het actuele aangifteformulier** voordat je haar
gebruikt `[te controleren]`. Neem rubrieknummers niet over in een stuk voor de ondernemer
zonder die markering.

| Rubriek | Wat erin hoort | Uit de administratie |
|---|---|---|
| 1a | Leveringen en diensten in Nederland, algemeen tarief (21%) | Omzetrekeningen met 21%, en de btw-rekening te betalen 21% |
| 1b | Leveringen en diensten in Nederland, verlaagd tarief (9%) | Omzetrekeningen met 9% |
| 1c | Leveringen en diensten in Nederland, overige tarieven behalve 0% | Alleen als die in de administratie voorkomen |
| 1d | Privégebruik | Correctieboekingen voor privégebruik, als de administratie die heeft |
| 1e | Leveringen en diensten belast met 0% of niet bij jou belast | Omzet met 0% of verlegde btw naar de afnemer in Nederland |
| 2a | Leveringen en diensten waarbij de btw naar jou is verlegd | Inkoop met verlegde btw (bijvoorbeeld onderaanneming) |
| 3a | Leveringen naar landen buiten de EU | Export |
| 3b | Leveringen naar en diensten in landen binnen de EU | Wat ook in de opgaaf ICP komt |
| 3c | Installatie en afstandsverkopen binnen de EU | Alleen als dat voorkomt |
| 4a | Leveringen en diensten uit landen buiten de EU | Inkoop van buiten de EU met verlegde btw |
| 4b | Leveringen en diensten uit landen binnen de EU | Inkoop uit de EU met verlegde btw |
| 5b | Voorbelasting | Btw op inkoopfacturen, de btw-rekening te vorderen |

Werkwijze:

1. Lees per rubriek de grondslag (omzet) en de btw uit de boekingen, niet uit een
   samenvattingsveld (`../../../shared/boekhoudpakket-valkuilen.md`).
2. Zet bij elke rubriek de rekeningen uit het rekeningschema die je gebruikte. Een
   rubriek zonder herkenbare rekening blijft leeg en wordt gemeld; leeg is niet nul
   (`../../../shared/absent-is-not-zero.md`).
3. Geeft het pakket een eigen btw-overzicht of aangifteconcept, leg het ernaast. Elk
   verschil met je eigen telling is een melding.

---

## Aansluiting

- **Saldo btw-rekeningen:** het saldo van de rekeningen te betalen en te vorderen btw over
  de periode tegenover het totaal van het overzicht. Een verschil noem je met bedrag en de
  boekingen die het verklaren, als je ze vindt.
- **Vorige aangifte:** is het saldo van de vorige periode afgeboekt (betaald of ontvangen)?
  Staat er nog een oud saldo, meld het.
- **Bank:** is de betaling van de vorige aangifte op de bank terug te vinden? Zo niet, meld
  het; betalen is een beslissing van de ondernemer.

---

## Controles op boekingen

Elke melding met datum, relatie, factuurnummer en bedrag.

| Controle | Waarom |
|---|---|
| Voorbelasting zonder factuur als bijlage | Aftrek van voorbelasting vraagt een factuur die aan de eisen voldoet |
| Factuur zonder btw-identificatienummer van de leverancier waar dat verwacht wordt | Mogelijk onvolledige factuur (`nl-fiscaal-kader.md`, onderdeel Facturen) |
| Factuur zonder KvK-nummer van de leverancier (lichte melding) | Geen btw-factuurvereiste en geen risico voor de aftrek; alleen ter informatie (`nl-fiscaal-kader.md`, onderdeel Facturen) |
| Verkoop zonder tarief of met een afwijkend tarief | Het tarief hoort bij het product of de dienst, niet bij de klant; afwijking navragen |
| "Btw verlegd" zonder btw-nummer van de afnemer | Bij verlegging hoort het nummer op de factuur |
| Buitenlandse zakelijke klant met Nederlandse btw | Mogelijk had het verlegd of 0% moeten zijn, of juist niet; laat beoordelen |
| Creditnota zonder oorspronkelijke factuur | Kan omzet of btw dubbel verlagen |
| Boeking met een datum in een eerder tijdvak, geboekt na de vorige aangifte | Kan een correctie op een eerdere aangifte vragen; laat beoordelen hoe |
| Kasverschillen of contante omzet zonder dagstaat | Omzet zonder onderbouwing is het eerste waar een controle naar vraagt |

**Kies nooit zelf het juiste tarief of de juiste behandeling.** De melding beschrijft wat je
ziet en welke vraag de accountant moet beantwoorden.

---

## Opgaaf ICP

Nodig als er leveringen of diensten zijn aan ondernemers in andere EU-landen waarbij de btw
is verlegd.

Per afnemer:

```
Land | btw-identificatienummer | leveringen (bedrag) | diensten (bedrag) | aantal facturen
```

- Het nummer komt van de factuur of uit de klantgegevens in het pakket. Ontbreekt het, dan
  is het een melding, nooit een invulling.
- Laat de geldigheid van elk nummer nagaan via VIES, de controle van de EU op
  btw-nummers.
- Het totaal van de ICP-lijst hoort aan te sluiten op de rubriek voor leveringen en
  diensten binnen de EU. Een verschil wordt genoemd.
- Het tijdvak van de opgaaf kan anders zijn dan dat van de aangifte `[te controleren]`.

---

## KOR

Doet de ondernemer mee aan de kleineondernemersregeling (vastgelegd in de bedrijfscontext of
in het pakket), dan maak je geen aangifteoverzicht maar een omzetbewaking:

```
Omzet kalenderjaar tot en met <datum>: € <bedrag> (uit de administratie)
Omzetgrens KOR volgens het kader: € 20.000 per kalenderjaar [te controleren]
```

Komt de omzet in de buurt van de grens, zeg dat in één zin en verwijs naar de accountant:
wat er bij overschrijding gebeurt, is maatwerk. Doet de ondernemer niet mee of is het
onbekend, dan stel je de vraag één keer en leg je het antwoord vast.

---

## Accountantspakket

In deze volgorde:

1. **Kop:** "Btw-overzicht <tijdvak>", met de regel "Voorbereid ter controle door de
   ondernemer of de accountant. Dit is geen fiscaal advies." en de datum.
2. **Basis:** afgesloten boeken tot en met <datum>, welke maanden zijn gecontroleerd en
   welke opnieuw afgesloten, en elke aanname waarmee de ondernemer akkoord ging.
3. **Overzicht per rubriek:** grondslag en btw, met de gebruikte rekeningen, en de
   markering `[te controleren]` bij de indeling.
4. **Aansluiting:** saldo btw-rekeningen tegenover het overzicht, verschillen benoemd.
5. **Twijfelachtige boekingen:** de lijst uit de controles, met per regel wat er nodig is
   (factuur opvragen, nummer opvragen, beoordelen).
6. **Opgaaf ICP:** de lijst per afnemer, als die er is.
7. **Vragen voor de accountant:** genummerd, kort, één vraag per regel.
8. **Termijn:** de uiterste datum volgens het kader, met `[te controleren]`.

Bijlagen alleen als bestand dat al in de administratie of de map van de ondernemer staat;
nooit volledige rekeningnummers of andere gegevens die volgens
`../../../shared/personal-data.md` niet in de uitvoer horen.
