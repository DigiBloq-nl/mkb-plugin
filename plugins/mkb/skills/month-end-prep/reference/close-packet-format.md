> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Opmaak van het afsluitpakket

Het afsluitpakket bestaat uit twee bestanden: een xlsx-werkmap en een
samenvatting van één pagina als pdf.

## Bestandsnamen

```
close-packet-2026-03.xlsx
close-packet-2026-03-summary.pdf
```

Gebruik jaar en maand volgens ISO 8601 (`JJJJ-MM`) in de bestandsnaam. Standaard
wordt opgeslagen op het bureaublad; gebruik het pad dat de ondernemer opgeeft
als hij dat doet.

---

## xlsx-werkmap: drie tabbladen

### Tabblad 1: Winst en verlies

Een opgemaakte kopie van de winst-en-verliesrekening uit het pakket voor de
maand. Twee kolommen: **Categorie** en **Bedrag**.

Verplichte regels (in deze volgorde):
1. Subtotaal omzet
2. Subtotaal inkoopwaarde van de omzet
3. **Brutowinst** (vet)
4. **Brutomarge %** (vet, opgemaakt als percentage)
5. Bedrijfskosten per categorie (elk op een eigen regel)
6. Totaal bedrijfskosten
7. **Nettoresultaat** (vet)

Voeg een kolom met de vergelijking met vorige maand toe als die gegevens er
zijn. Maak bedragen op als valuta van het bedrijf: `€ #.##0,00` bij euro (of
de landinstelling `nl-NL`); een andere valuta met de ISO-code
(`../../../shared/currency-and-locale.md`). Negatieve bedragen in rood.

### Tabblad 2: Aansluiting

Bijschrijvingen in de administratie naast uitbetalingen van de providers.

Kolommen:
| Kolom | Bron |
|---|---|
| Datum (administratie) | Datum van de bijschrijving in de administratie |
| Bedrag (administratie) | Bedrag van de bijschrijving |
| Provider | PayPal / Shopify / Stripe / andere (export) |
| Datum (provider) | Datum waarop de uitbetaling op de bank kwam |
| Bedrag (provider) | Netto uitbetaling van de provider |
| Verschil | Bedrag in de administratie min bedrag van de provider |
| Status | RECONCILED / MISSING_IN_LEDGER / UNMATCHED_DEPOSIT / DATE_MISMATCH / UNRECONCILED_IN_LEDGER |

De statuscodes blijven in het Engels, zodat ze overeenkomen met de logica in
[paypal-settlements.md](paypal-settlements.md). Zet er voor de lezer een
legenda onder: aangesloten, ontbreekt in de administratie, bijschrijving
zonder uitbetaling, datum wijkt af, nog niet verwerkt in de administratie.

`UNRECONCILED_IN_LEDGER` is het geval van ingelezen bankmutaties: de
uitbetaling is een regel in de administratie die nog niet aan een document is
gekoppeld (de gewone situatie in Xero).

Kleur de kolom Status:
- RECONCILED: groene vulling
- DATE_MISMATCH of UNRECONCILED_IN_LEDGER: gele vulling
- MISSING_IN_LEDGER of UNMATCHED_DEPOSIT: rode vulling

### Tabblad 3: Acties

Alle open meldingen uit de afvinklijst. Kolommen:
| Kolom | Toelichting |
|---|---|
| Categorie | Heeft aandacht nodig (niet gecategoriseerd of niet verwerkt) / Bon ontbreekt / Dubbel / Aansluitmelding |
| Datum | Transactiedatum (`dd-mm-jjjj`) |
| Bedrag | Bedrag, in de valuta van het bedrijf |
| Leverancier / klant | Naam |
| Omschrijving | Wat er mis is en wat er moet gebeuren |

Zijn er geen open punten, toon dan één regel: "Geen open acties, de boeken zijn
schoon."

### Tabblad 4: Lonen (alleen als er loongegevens zijn)

De totalen uit stap 5a naast wat de administratie heeft geboekt. Eén regel per
loonrun plus een totaalregel. Kolommen:

| Kolom | Bron |
|---|---|
| Loonrun | Datum van de run |
| Brutoloon | Totaal uit de loonjournaalpost of export |
| Af te dragen loonheffingen | Totaal uit dezelfde bron |
| Werkgeverslasten | Totaal uit dezelfde bron |
| Nettoloon | Totaal uit dezelfde bron |
| Loonkosten in de administratie | De loonkostenregels van de maand uit het pakket, gekoppeld op datum |
| Verschil | Administratie min de loonkosten uit de bron, gemeld boven 0,50 |

Alleen totalen. Geen namen van medewerkers of bedragen per persoon op dit
tabblad: het aantal loonruns en de totalen van de maand zijn wat een
accountant nodig heeft. Neem de bedragen over zoals ze in de bron staan;
bereken niets.

---

## Samenvatting als pdf: één pagina

Opbouw (van boven naar beneden):

```
[Bedrijfsnaam]                     Afsluitpakket, [maand jaar]
────────────────────────────────────────────────────────────

KERNCIJFERS
Omzet           € XX.XXX
Brutomarge      XX%
Nettoresultaat  € XX.XXX
Lonen           € XX.XXX (X runs)     [alleen als er loongegevens zijn]

TOELICHTING
[toelichting van 150 tot 250 woorden in gewone taal uit stap 7]

ACTIES
X posten met aandacht nodig · X ontbrekende bonnen · X open meldingen
[of "De boeken zijn schoon, geen open punten." als alles klopt]

────────────────────────────────────────────────────────────
Gemaakt op [dd-mm-jjjj] · Gemaakt met Claude
```

Gebruik een rustig schreefloos lettertype (Helvetica of vergelijkbaar). Geen
logo nodig. Houd de marges aan alle kanten op minstens 2 cm, zodat het netjes
afdrukt. De valuta in de kerncijfers is die van het bedrijf.

**De pdf maken:** gebruik de Python-bibliotheek `xlsxwriter` of `reportlab` als
je een script draait, of laat Claude de inhoud opmaken en exporteren via de
afdrukfunctie (afdrukken als pdf) van de koppeling met de computer. De
ondernemer kan de pdf ook afdrukken vanaf het tabblad Winst en verlies als er
geen script beschikbaar is.
