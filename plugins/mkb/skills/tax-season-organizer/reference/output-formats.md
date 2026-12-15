> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Opbouw van de uitvoer

De opbouw van elk stuk. Alle stukken openen met de regel "Voorbereid ter controle door je
accountant. Dit is geen fiscaal advies." in de kop van het document zelf, niet alleen in de chat.

---

## Pad 1: jaaroverzicht voor de inkomstenbelasting (eenmanszaak, vof)

Onderdelen in deze volgorde:

1. **Kop:** H2 "Jaaroverzicht <boekjaar> voor de accountant", met de rechtsvorm. Subregel:
   datum van opstellen, "Voorbereid ter controle door je accountant" en "Geen fiscaal advies".

2. **Basis:** afgesloten boeken tot en met <datum>, het boekjaar, en de rechtsvorm met bron.

3. **Winst volgens de administratie:** omzet, kosten en winst over het boekjaar, met de
   vergelijking met het vorige jaar als die beschikbaar is.

4. **Afsluitposten:** de tabel uit `calculation-assumptions.md` met status per post.

5. **Gegevens voor de aangifte:** urenregistratie (aanwezig of niet, met de markering bij het
   urencriterium uit het kader), investeringen in het jaar, voorlopige aanslagen met de bron,
   privé-onttrekkingen en -stortingen, en bij een vof de winstverdeling volgens de afspraak.

6. **Betalingen aan derden:** het overzicht uit onderdeel C, als het is gemaakt.

7. **Wat niet is meegenomen:** de lijst uit `calculation-assumptions.md`.

8. **Vragen en ontbrekende stukken:** genummerd, één per regel, met per regel wie het oplost
   (ondernemer of accountant).

---

## Pad 2: jaarafsluitingspakket voor de vennootschapsbelasting (bv)

1. **Kop:** H2 "Jaarafsluiting <boekjaar>, <naam bv>". Subregel: datum, "Voorbereid ter
   controle door je accountant" en "Geen fiscaal advies".

2. **Basis:** zoals bij pad 1.

3. **Resultaat volgens de administratie:** omzet, kosten en resultaat vóór belasting, met
   vergelijking.

4. **Afsluitposten:** de tabel met status per post.

5. **Dga en aandeelhouders:** rekening-courant (begin, mutaties, eind), gebruikelijk loon in
   de salarisadministratie (aanwezig of niet, geen beoordeling van de hoogte), dividend in het
   jaar met de datum van het besluit als die er is.

6. **Voorlopige aanslag VPB:** ontvangen en betaald, met de bron.

7. **Groepsstructuur en jaarrekening:** holding of deelnemingen volgens de ondernemer; de
   deponering van de jaarrekening bij de KvK als vraag voor de accountant, met
   `[te controleren]` bij de termijn.

8. **Betalingen aan derden, wat niet is meegenomen, vragen en ontbrekende stukken:** zoals bij
   pad 1.

---

## Onderdeel C: overzicht betalingen aan zzp'ers en andere derden

1. **Kop:** H2 "Betalingen aan derden <boekjaar>". Subregel: datum, "Voorbereid ter controle
   door je accountant" en "Geen fiscaal advies".

2. **Samenvatting:** aantal relaties, totaal betaald, aantal relaties waarvan KvK- of
   btw-nummer ontbreekt, aantal mogelijke dubbele namen.

3. **Tabel:** relatie, totaal betaald, bronnen, KvK-nummer (aanwezig, ontbreekt, onbekend),
   btw-nummer (aanwezig, ontbreekt, onbekend), opmerkingen. Gesorteerd van hoog naar laag.

4. **Ontbrekende gegevens:** genummerde lijst van relaties waarvan een nummer moet worden
   opgevraagd, met het betaalde bedrag.

5. **Mogelijke dubbelen:** paren namen die misschien dezelfde relatie zijn, met beide bedragen
   en het gezamenlijke totaal. Niet samengevoegd.

6. **Opmerking voor de accountant:** dat het overzicht kan dienen voor de beoordeling van
   opdrachtrelaties en voor een eventuele opgaaf van betalingen aan derden, en dat beide
   `[te controleren]` zijn.
