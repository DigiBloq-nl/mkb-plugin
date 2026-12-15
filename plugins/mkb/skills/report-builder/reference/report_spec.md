> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Opmaak van de rapportspecificatie

Elk rapport wordt eerst in deze vorm gegoten, voordat er gegevens worden opgehaald. De specificatie is wat wordt bewaard, en wat een rapport herhaalbaar maakt.

---

## De opmaak

```
Naam rapport:  <kort, herkenbaar voor de ondernemer>
Ritme:         eenmalig | wekelijks | maandelijks | per kwartaal
Periode:       <wat elke run beslaat>
Vergelijking:  <vorige periode | zelfde periode vorig jaar | doel | geen>
Indeling:      <dimensie, of geen>

Cijfers:
  <naam>  =  <berekening>  [bron]
  <naam>  =  <berekening>  [bron]

Bronnen:       <gebruikte koppelingen, of "geüpload bestand">
Btw:           <bedragen exclusief of inclusief btw>
Toelichting:   <alles wat de ondernemer heeft verduidelijkt>
```

---

## Uitgewerkt voorbeeld 1: de klassieker

**De ondernemer zei:** "Elke maandag: omzet per vestiging tegenover vorig jaar, ouderdomsanalyse debiteuren, loonkostenpercentage."

```
Naam rapport:  Maandagpakket
Ritme:         wekelijks, maandag
Periode:       de afgelopen 7 dagen
Vergelijking:  dezelfde 7 dagen vorig jaar
Indeling:      vestiging

Cijfers:
  Omzet                =  som van factuurbedragen, exclusief btw                [boekhoudpakket]
  Debiteuren           =  openstaande facturen in termijnen 0-30 / 31-60 / 61+ dagen over de vervaldatum   [boekhoudpakket]
  Loonkostenpercentage =  loonkosten / netto-omzet                              [boekhoudpakket]

Bronnen:       boekhoudpakket (Moneybird)
Btw:           exclusief
Toelichting:   Loonkosten gemeten tegen de omzet, niet tegen de totale kosten (bevestigd).
               Debiteuren voor het hele bedrijf, niet per vestiging.
```

Let op wat is afgeleid en wat is gevraagd. Cijfer, indeling en vergelijking kwamen zo uit de zin. Alleen de noemer van de loonkosten en de indeling van de debiteuren vroegen om een vraag.

---

## Uitgewerkt voorbeeld 2: geen koppelingen

**De ondernemer zei:** "Ik wil elke maand een rapport met welke producten het meest opleveren."

```
Naam rapport:  Winstgevendheid per product, maandelijks
Ritme:         maandelijks, eerste werkdag
Periode:       vorige kalendermaand
Vergelijking:  de maand daarvoor
Indeling:      product

Cijfers:
  Omzet         =  som van regelbedragen per artikelnummer, exclusief btw   [geüploade omzet-CSV]
  Aantallen     =  som van aantallen per artikelnummer                      [geüploade omzet-CSV]
  Brutomarge    =  (omzet - inkoopwaarde) / omzet                           [geüploade omzet-CSV]

Bronnen:       geüpload bestand, maandelijkse omzetexport
Btw:           exclusief
Toelichting:   De export moet een kolom met inkoopwaarde bevatten. Ontbreekt die,
               rapporteer dan alleen omzet en aantallen en zeg dat de marge niet
               beschikbaar is.
```

De route zonder koppeling levert precies dezelfde vorm van specificatie op. Niets aan het rapport is minder, behalve waar de gegevens zelf ontbreken.

---

## Uitgewerkt voorbeeld 3: pijplijn, over bronnen heen

**De ondernemer zei:** "Laat me elke maand zien hoe de pijplijn omzet en wat hij echt waard is."

```
Naam rapport:  Pijplijnconversie, maandelijks
Ritme:         maandelijks
Periode:       vorige kalendermaand
Vergelijking:  de maand daarvoor
Indeling:      dealfase

Cijfers:
  Nieuwe deals        =  aantal deals aangemaakt in de periode          [HubSpot]
  Gewonnen deals      =  aantal deals gewonnen in de periode            [HubSpot]
  Slagingspercentage  =  gewonnen deals / afgesloten deals              [HubSpot]
  Gewogen pijplijn    =  som van (dealwaarde x kans van de fase)        [HubSpot]
  Gerealiseerde omzet =  in de periode betaalde facturen                [boekhoudpakket]

Bronnen:       HubSpot, boekhoudpakket
Btw:           exclusief
Toelichting:   Gerealiseerde omzet komt bewust uit de administratie, niet uit het CRM.
               Dealwaarden in een CRM zijn verwachtingen; facturen zijn feiten.
```

---

## Regels die specificaties eerlijk houden

**Elk cijfer noemt zijn bron.** Een cijfer zonder bron is een cijfer dat volgende maand niemand kan namaken.

**Berekeningen worden uitgeschreven, niet geïmpliceerd.** "Loonkostenpercentage" zegt op zich niets. "Loonkosten gedeeld door netto-omzet" is te controleren.

**Onduidelijkheden gaan in de toelichting, niet stil opgelost.** Verduidelijkt de ondernemer iets, schrijf dan op wat hij zei. Over zes maanden is die toelichting het enige bewijs van waarom het getal zo wordt berekend.

**Eén rapport, één doel.** Beschrijft een ondernemer acht cijfers die niets met elkaar te maken hebben, dan zijn het waarschijnlijk twee rapporten. Stel de splitsing voor in plaats van één onleesbaar pakket te bouwen.
