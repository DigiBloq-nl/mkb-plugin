> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Controleren en afwijkingen

De drieweg-controle, en hoe je verwoordt wat hij vindt.

---

## Wat je naast elkaar legt

| Document | Beantwoordt |
|---|---|
| Inkooporder | Wat er is besteld, tegen welke prijs |
| Ontvangstbon of pakbon | Wat er echt is binnengekomen |
| Inkoopfactuur | Wat er in rekening wordt gebracht |

Een schone drieweg-controle betekent dat alle drie overeenkomen binnen de
marge. Zo'n factuur heeft niet meer nodig dan een blik.

Veel kleine bedrijven maken geen inkooporders. **Een ontbrekende inkooporder
is geen afwijking**; het is de normale situatie voor veel facturen die hier
langskomen. Noteer het en ga door. Behandel een ontbrekende inkooporder alleen
als probleem als de ondernemer heeft gezegd dat hij inkooporders verplicht
stelt boven een bepaald bedrag.

---

## Marges

Vraag de ondernemer één keer en onthoud het antwoord. Zinnige standaarden als
hij geen beleid heeft (aandachtsgrenzen in de valuta van het bedrijf, geen
wettelijke grenzen, `../../../shared/currency-and-locale.md`):

- **Prijsverschil:** markeren boven 2% of € 25 per regel, wat het grootst is
- **Aantalverschil:** elk teveel markeren
- **Verzend- en brandstoftoeslagen die niet op de inkooporder staan:**
  markeren boven € 50
- **Verschil in het totaal:** markeren boven 1% van de waarde van de
  inkooporder

De ongelijkheid is bewust. Meer stuks gefactureerd krijgen dan er zijn
geleverd is altijd een fout of erger; een kleine prijsbeweging is vaak gewoon
de markt.

---

## Soorten afwijkingen en hoe je ze zegt

Elke afwijking krijgt de leverancier, het factuurnummer, beide getallen en het
effect in euro. Vage afwijkingen worden genegeerd.

*(Voorbeelden met fictieve leveranciers en bedragen.)*

**Prijs boven de inkooporder**
> Groothandel Bakker, factuur 88231, regel 2: gefactureerd € 1.240 per stuk,
> de inkooporder zegt € 1.160. Twee stuks. € 160 te veel.

**Meer gefactureerd dan ontvangen**
> Jansen Filters, factuur 4471: 12 filters gefactureerd, de ontvangstbon
> toont er 8. € 84 te veel. Voor de andere 4 is niets afgetekend.

**Ontvangen maar nooit gefactureerd**
> Ontvangstbon 2201 van Groothandel Bakker, 14-03, heeft geen bijbehorende
> factuur. Hij komt nog, of hij is gemist. Goed om te weten voordat de maand
> wordt afgesloten.

**Gefactureerd, nooit ontvangen**
> Van Leeuwen Gereedschap, factuur 55019 van € 612. Geen ontvangstbon. Vraag
> of dit is verzonden.

**Dubbel**
> Groothandel Bakker, factuur 88231, komt twee keer voor: op 02-03 gemaild als
> pdf en nog eens op het rekeningoverzicht van maart. Zelfde factuurnummer.
> Een van de twee is een kopie.

**Onleesbaar veld**
> Foto van een factuur van Klimaatgroothandel Noord, totaal onleesbaar door
> schittering. Leverancier en datum zijn duidelijk. Ik heb het totaal nodig
> voordat deze kan worden klaargezet.

---

## Rekeningoverzichten

Rekeningoverzichten van leveranciers zijn er om gaten te vinden, niet om
boekingen te maken.

Sluit de openstaande posten op het overzicht aan met wat in de administratie
staat:

- Op het overzicht, niet in de boeken: een factuur die de ondernemer nooit
  heeft ontvangen. Vraag de leverancier om een kopie.
- In de boeken, niet op het overzicht: vaak al betaald en verwerkt. Controleer
  dat voordat je erachteraan gaat.
- Bedragen wijken af: meestal is een creditnota of een gedeeltelijke betaling
  de reden.

**Maak nooit een inkoopfactuur van een regel op een rekeningoverzicht.** Zo'n
regel heeft geen factuurdetails, geen regels en geen btw-uitsplitsing. Wie hem
boekt, maakt een boeking die later niemand kan controleren.

---

## Doorzetten naar wie het moet oplossen

Sommige afwijkingen zijn aan de ondernemer, sommige aan de leverancier. Sorteer
ze voordat je ze laat zien:

- **De ondernemer beslist:** vragen over de boeking, of een prijsverhoging
  wordt geaccepteerd, of er minder wordt betaald
- **De leverancier moet antwoorden:** te weinig geleverd, ontbrekende
  facturen, kosten voor niet geleverde goederen
- **De boekhouder handelt het af:** correcties in een eerdere periode, alles
  wat al is afgesloten

Stel het bericht aan de leverancier op voor de tweede groep, maar het gaat
niet weg zonder goedkeuring. Zie `payment_run.md` voor hoe geschillen samengaan
met een geplande betaling.
