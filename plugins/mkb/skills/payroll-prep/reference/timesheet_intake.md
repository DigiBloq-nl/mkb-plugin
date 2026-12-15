> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Uren binnenhalen

De periode en het personeelsbestand vastleggen, en de uren binnenhalen waar ze ook staan.

---

## Periode vastleggen

Bevestig alle vier voordat je iets ophaalt:

- **Begin en einde van de periode:** beide data inbegrepen
- **Betaaldatum:** wanneer het geld werkelijk op de rekening staat
- **Verloningsperiode:** per maand, per vier weken of per week
- **Wie er in deze run zit:** uurloners, medewerkers met een vast salaris, of beide

Per maand en per vier weken worden vaak door elkaar gehaald. Per maand is 12 runs per jaar, per vier weken 13. Zegt de ondernemer "elke maand" en liep de vorige periode van de 2e tot en met de 29e, vraag het dan na in plaats van het aan te nemen.

**Periodegrenzen tellen het zwaarst aan het eind van de maand.** Een week over de 31e heeft uren in twee maanden voor de projectadministratie, maar valt in één verloning. Houd de loonperiode heel en laat de boeking de splitsing doen.

---

## Personeelsbestand

Haal de lijst met actieve medewerkers op (uit het salarispakket of van de ondernemer) en vergelijk hem met de vorige run.

| Wijziging | Wat je doet |
|---|---|
| In dienst midden in de periode | Bevestig de begindatum en dat uren daarvoor niet meetellen; geef de indiensttreding door aan de salarisadministratie |
| Uit dienst | Bevestig de laatste werkdag en het openstaande verlofsaldo; de eindafrekening (uitbetaling van verlof, vakantiegeld) rekent de salarisadministratie |
| Met verlof | Bevestig betaald of onbetaald, en of er verlofuren worden opgenomen |
| Ziek | Bevestig de eerste ziektedag en of de ziekmelding is doorgegeven waar dat moet; geef de ziektedagen apart door |
| Vorige periode betaald, nu afwezig | Meld het. Dit is een vertrek dat niemand heeft vastgelegd, of een ontbrekende urenstaat |
| Nieuw, zonder indiensttreding | Meld het. Betaal nooit iemand die niet in het personeelsbestand staat |

---

## Bron: het salarispakket (Loket, Nmbrs of een ander)

Er is geen directe koppeling in deze plugin. Het salarispakket komt binnen via een export die de ondernemer aanlevert, of via een koppeling die met `build-connector` is gemaakt.

Wat je eruit nodig hebt:

| Gegeven | Waarvoor |
|---|---|
| Personeelsbestand met dienstverband en status | Wie er in deze run zit |
| Uurloon of salaris per persoon, met ingangsdatum | De controle op loonwijzigingen; nooit van een urenstaat |
| Verlofsaldo per persoon | De controle op verlof boven het saldo |
| De vorige verloning (uren per persoon, totale loonkosten) | De vergelijking met de vorige periode |
| Het invoerformaat dat de salarisadministratie gebruikt | Het mutatieoverzicht in de goede vorm aanleveren |

Drie dingen om goed te doen:

- **Status en "actief" zijn niet hetzelfde.** Iemand die als actief staat, kan met onbetaald verlof zijn of uit dienst gaan. Lees beide voordat je iemand meeneemt.
- **Eén medewerker kan meerdere looncomponenten hebben** (gewone uren, toeslaguren, vaste toelagen). Neem de component waar uren tegenover staan, niet de eerste in de lijst.
- **Een export kan in delen komen.** Lees alle pagina's of tabbladen voordat je optelt; een half personeelsbestand laat stil iemand weg.

Bevat een export een BSN, geboortedatum, woonadres of IBAN, lees eroverheen en neem het nergens over (`../../../shared/personal-data.md`).

---

## Bron: spreadsheet, tijdregistratie-export of urenbriefje

De meest voorkomende route. Kleine ploegen werken met papier, een gedeelde lijst of een foto van een whiteboard.

Accepteer elke redelijke opmaak en koppel de kolommen. Verwachte kolommen, hoe ze ook heten:

- Naam of personeelsnummer
- Datum
- Begintijd, eindtijd
- Pauze in minuten, of een vermelding dat de pauze al is afgetrokken
- Uren, als de lijst al is opgeteld
- Project, kostenplaats of werkbon, als dat wordt bijgehouden
- Soort uren: gewoon, overwerk, verlof, ziekte, feestdag, onbetaald

**Vraag hoe de lijst met pauzes omgaat.** Een lijst waarop de lunch al is afgetrokken en die wordt verwerkt alsof dat niet zo is, kort iedereen een half uur per dag. Deze ene vraag voorkomt de meest voorkomende fout bij uploads.

Is de lijst al opgeteld, reken dan toch opnieuw uit de kloktijden als die er zijn. Zijn er alleen totalen, gebruik die dan en zeg dat: de controles die kloktijden nodig hebben draaien dan niet, en de ondernemer moet weten welke vangnetten uit staan.

---

## Gelijktrekken

Maak één regel per persoon per dag:

```
persoon | datum | begin | eind | pauze_min | gewoon | overwerk | verlof | ziekte | feestdag | project
```

Regels die het eerlijk houden:

- Een dienst over middernacht hoort bij de dag waarop hij begon, tenzij de regeling van de ondernemer anders zegt
- Overlappende regels voor één persoon worden nooit automatisch samengevoegd: ze worden gemeld
- Een regel met een begintijd en geen eindtijd krijgt onbekende uren, geen geschatte
- Afronden volgt de regel van de ondernemer; zonder regel rond je helemaal niet af

---

## Uitgewerkt voorbeeld

Installatiebedrijf Van Dijk (fictief), maart, vijf man in de ploeg.

- Geen salarispakket gekoppeld. Ruud uploadde een gedeelde lijst met begin- en eindtijden, pauzes niet afgetrokken.
- Bevestigd: pauze is 30 minuten onbetaald, dagelijks, niet geklokt.
- Personeelsbestand gelijk aan vorige periode, op één nieuwe leerling na: Dewi, begonnen op woensdag 11-03.
- Eén regel van Mark op 12-03 heeft een begintijd van 06:40 en geen eindtijd.

Gemeld: 5 mensen, 790 uur leesbaar, 1 dienst zonder eindtijd (Mark, donderdag), 1 nieuwe medewerker van wie de uren en de indiensttreding moeten worden bevestigd (Dewi, begonnen 11-03).
