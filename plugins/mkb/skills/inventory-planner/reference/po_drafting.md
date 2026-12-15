> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Inkooporders en mails aan leveranciers

Een goedgekeurde inkooplijst omzetten in documenten, en het goedkeuringsmoment vóór beide. Namen en bedragen in de voorbeelden zijn verzonnen; bedragen exclusief btw.

---

## Het goedkeuringsmoment

Een inkooporder legt geld van de ondernemer vast en een mail aan een leverancier gaat weg onder diens naam. Geen van beide gebeurt zonder uitdrukkelijk ja.

Zeg vóór je het vraagt:

> Groothandel Van Dijk: 8 artikelen, 640 stuks, € 4.180. Groothandel De Vries: 3 artikelen, € 2.290.
> Totaal € 6.470 over twee inkooporders, exclusief btw. Zal ik ze klaarzetten?

**Het totaalbedrag staat vóór de vraag.** De ondernemer beslist over geld, en stuks alleen vertellen niet wat die moet weten.

Laat per leverancier goedkeuren, niet per inkooplijst. Een ondernemer wil misschien de bestelling bij de ene vandaag en bij de andere volgende week, en een alles-of-niets-ja levert een nee op.

---

## Opbouw van een inkooporder

Eén inkooporder per leverancier. Standaardinhoud:

- Ordernummer, volgens de bestaande nummering van de ondernemer als die er is; vraag het in plaats van een nieuwe reeks te beginnen
- Datum, en de gewenste leverdatum op basis van de levertijd
- Afleveradres en factuuradres, met de bedrijfsgegevens van de ondernemer (KvK-nummer en btw-identificatienummer zoals ze in de administratie staan; nooit zelf invullen)
- Regels: artikelnummer, omschrijving, aantal, verpakking of eenheid, prijs per stuk, regelbedrag
- Subtotaal, verwachte verzendkosten, totaal exclusief btw
- De voorwaarden, betaalwijze en contactpersoon van de ondernemer, en een verwijzing naar de eigen inkoopvoorwaarden als die er zijn

**Gebruik de laatst bekende prijs per artikel en zeg van wanneer die is.** Een prijs van vier maanden oud is prima om mee te werken; een prijs die als actueel wordt gepresenteerd terwijl hij dat niet is, levert later een discussie over het verschil op. Is er geen bekende prijs, laat het veld dan leeg in plaats van te gokken; de leverancier vult de prijs in.

---

## Mail aan de leverancier

Lees het gedeelde stemprofiel in `../../../shared/voice-profile.md` voordat je schrijft. Deze mails gaan onder de naam van de ondernemer naar mensen met wie die een echte relatie heeft, en een bericht dat klinkt als software beschadigt die.

Houd het kort. De nuttige inhoud is:

- Wat er wordt besteld, of een verwijzing naar de bijgevoegde inkooporder
- Wanneer het binnen moet zijn, en waarom als de tijd krap is
- Een eventuele vraag: beschikbaarheid, een vervangend artikel, een prijscontrole
- Hoe de ondernemer de bevestiging wil ontvangen

Te vermijden: excuses voor het bestellen, te veel uitleg, en beleefdheden die de ondernemer zelf niet zou schrijven.

**Een vraag over de prijs is de moeite waard als de laatst bekende prijs oud is.** "Is dit nog € 14,80 per doos?" kost één regel en voorkomt het verschil dat `ap-processor` anders meldt als de factuur binnenkomt.

---

## Vervangende artikelen en nalevering

Komt een leverancier terug met een vervangend artikel of een gedeeltelijke levering:

- Bereken de dagen voorraad opnieuw op wat er echt komt, niet op wat er besteld is
- Meld het gat en of de datum waarop het op is verandert
- Accepteer nooit een vervangend artikel namens de ondernemer. Een ander artikelnummer is een beslissing over wat er bij een klant wordt ingebouwd

---

## Overdracht aan crediteurenbeheer

Is een boekhoudpakket gekoppeld dat inkooporders kan vastleggen (controleer in de toollijst van de gekoppelde server welke schrijfacties er zijn), dan gaan goedgekeurde inkooporders na een ja van de ondernemer het pakket in, zodat `ap-processor` bij binnenkomst van de factuur de drieweg-controle kan doen: wat er besteld is, wat er binnenkwam, wat er gefactureerd is.

Is dat niet zo, bewaar de inkooporders dan als bestanden en zeg de ondernemer dat zij het record zijn om tegen te controleren. Een inkooporder die niemand later terugvindt, vangt geen te hoge factuur.

---

## Ritme in de agenda

Is Google Agenda gekoppeld, bied dan een terugkerend blok aan voor de voorraadronde: wekelijks of om de week, afhankelijk van de levertijden.

Dit werkt veel beter als ritme dan als noodgeval. Een ondernemer die elke dinsdag twintig minuten naar de inkooplijst kijkt, heeft zelden iets niet op voorraad. Een die kijkt als een klant ergens om vraagt, heeft het probleem al.

Bied het één keer aan. Zegt de ondernemer nee, vraag het dan niet opnieuw.

---

## Uitgewerkt voorbeeld

De bestelling van Ruud voor juni, na goedkeuring.

**Inkooporder 2041, Groothandel Van Dijk**, gewenste levering 12-06
- 240 st. paneelfilter F7 592 x 592 mm, € 3,70 per stuk, € 888,00
- 24 st. condensator 45/5 µF, € 11,40 per stuk, € 273,60
- 6 st. magneetschakelaar 2-polig 30 A, € 18,90 per stuk, € 113,40
- Subtotaal € 1.275,00 exclusief btw, verzendkosten volgens de gebruikelijke afspraken

Mail aan de vertegenwoordiger van Ruud klaargezet, drie zinnen, met de vraag of de filterprijs nog geldt en een bevestiging van levering op donderdag. Aangehouden tot Ruud goedkeurt.
