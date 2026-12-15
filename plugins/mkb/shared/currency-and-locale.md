> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valuta, land en boekjaar: regel voor de hele plugin

Geldt voor: **elke skill die een bedrag, een datum in tekst of een periode
("dit kwartaal", "dit jaar tot nu toe") geeft.** Deze plugin is gemaakt voor
Nederlandse ondernemers: standaard euro, Nederlandse notatie en de
Nederlandse regels uit `shared/nl-fiscaal-kader.md`. Maar ook hier gaat de
bedrijfscontext voor: een bedrijf dat in een ander land zit of in een andere
valuta factureert, krijgt geen Nederlandse aannames opgelegd.

---

## Waar de waarden vandaan komen

Drie velden in het blok `## Business context`, vastgelegd door `smb-onboard`
(opmaak in `skills/smb-onboard/reference/onboard-checklist.md`):

```
- **Country:** <ISO 3166 tweeletterige code, bijvoorbeeld NL, BE, DE>
- **Currency:** <ISO 4217 code waarin het bedrijf factureert, meestal EUR>
- **Financial year end:** <dag en maand, meestal 31 december>
```

**Lees ze uit het boekhoudpakket voordat je het vraagt.** Als er een
boekhoudkoppeling werkt, staan ze meestal in de gegevens van de administratie
(bijvoorbeeld `get_organisation_info` en `get_organisation_financial_year` bij
Xero, of `get_organization` bij Zoho Books met `country_code`,
`currency_code` en `fiscal_year_start_month` als maandindex vanaf nul: `0` is
januari, dus het boekjaar eindigt op de laatste dag van de maand voor die
index). Voor Moneybird en Digibloq: gebruik wat de toollijst van de
gekoppelde server biedt; veldnamen verschillen per pakket. Haal op wat de
koppeling geeft en vraag alleen naar wat ontbreekt.

**Ontbreken ze als een skill draait,** vraag het dan één keer, in één vraag:
*"In welk land zit je bedrijf, en in welke valuta factureer je?"* Sla het
antwoord op in het blok, zodat het nooit opnieuw wordt gevraagd. Houd het
resultaat er niet op tegen: werk deze sessie met het antwoord als de
ondernemer midden in een taak zit en het liever later vastlegt.

**Leid een land nooit af uit een pakket.** Een Moneybird-administratie is niet
automatisch Nederlands, een Xero-administratie niet automatisch Brits. Lees
de gegevens of vraag het.

---

## Bedragen

- **Euro in Nederlandse notatie:** `€ 1.240`, `€ 18.400,00`, `€ 0,50`. Spatie
  na het euroteken, punt als duizendtalscheiding, komma voor de centen.
- **Andere valuta met ISO-code:** factureert of betaalt het bedrijf ook in een
  andere valuta, gebruik dan de code (`USD 1,240.00` wordt `USD 1.240,00`
  in Nederlandse notatie). Een betaalprovider die in een andere valuta
  uitbetaalt, wordt in die valuta getoond met de uitbetaalvaluta erbij, nooit
  stilletjes omgerekend.
- **De valuta is de opgeslagen valuta.** Elk bedrag dat een skill geeft, staat
  in de `Currency` van het bedrijf.
- **Getalnotatie in spreadsheets:** `€ #.##0,00` (of landinstelling `nl-NL`).
  Negatieve bedragen in rood blijft gelden.
- **Afkortingen:** `€ 43k`, `€ 1,2 mln`.
- **Bedragen zijn decimalen, nooit drijvende-kommagetallen.** Reken in centen of
  met decimale getallen en rond pas af bij het tonen. Een verschil van één cent
  door afronding is een bevinding, geen detail.

---

## Drempels

Skills hanteren afrondings- en aandachtsdrempels ("meld een verschil boven
0,50", "uitgaven boven 25 zonder bon").

- **Schrijf drempels als getallen in de opgeslagen valuta.** `0,50`, `25` en
  `200` zijn de afrondings- en aandachtsgrenzen van de plugin in de valuta
  waarin het bedrijf factureert. Het zijn grenzen voor oplettendheid, geen
  wettelijke grenzen, en ze hoeven niet te worden omgerekend.
- **Een wettelijke drempel noemt zijn regeling.** Bijvoorbeeld de omzetgrens
  van de KOR of de grens voor de opgaaf ICP. Een skill die zo'n grens gebruikt,
  noemt de regeling, haalt het bedrag uit `shared/nl-fiscaal-kader.md` en past
  het alleen toe als `Country` NL is. Staat het bedrag daar als te controleren,
  noem het dan zo.

---

## Landgebonden routes

Sommige skills zijn gebouwd voor de regels van één land. Ze doen niet alsof dat
anders is:

- **Controleer `Country` voordat je de landgebonden route draait.** Is het niet
  het land waarvoor de route is gebouwd, zeg dat in één regel, zeg wat de skill
  nog wel kan, en stop met de landgebonden berekening. Voorbeeld: *"De
  btw-voorbereiding is gebouwd voor de Nederlandse aangifte. Je administratie
  staat in België, dus ik maak een afgesloten overzicht voor je boekhouder in
  plaats van een Nederlandse aangifte."*
- **Voer nooit een Nederlandse berekening uit voor een niet-Nederlands bedrijf
  en noem het een schatting.** Een fout belastingbedrag met een zeker label is
  precies wat deze regel moet voorkomen.
- **Routes die nu zo zijn afgebakend:** `tax-season-organizer` en `/tax-prep`
  (btw-voorbereiding en jaarafsluiting voor IB of VPB, Nederland),
  `grant-rfp-writer` (Nederlandse subsidies via RVO en aanbestedingen via
  TenderNed), `hiring-screener` (Nederlandse indiensttreding),
  `job-post-builder` (arbeidsvoorwaarden en aanbiedingsbrief naar Nederlands
  recht, met voorbehoud), `payroll-prep` en `plan-payroll` (voorbereiding voor
  de salarisadministratie, geen loonberekening).

---

## Periodes en datums

- **"Dit kwartaal", "dit jaar tot nu toe", "vorig boekjaar" volgen het
  `Financial year end`,** niet het kalenderjaar, tenzij de ondernemer
  kalenderjaar zegt. Bij de meeste Nederlandse bedrijven valt het boekjaar
  samen met het kalenderjaar, maar controleer het. Bepaal de data van het
  boekjaar één keer per run en gebruik ze opnieuw.
- **Btw-tijdvakken zijn vaste kalenderperiodes** (maand, kwartaal of jaar),
  los van het boekjaar. Q1 voor de btw is januari tot en met maart.
- **Datums in tekst:** `dd-mm-jjjj` (15-12-2026) of uitgeschreven
  (15 december 2026). **Datums in bestandsnamen** blijven overal ISO
  `JJJJ-MM-DD`.
- **Weken beginnen op maandag**, weeknummers volgens ISO 8601.
- **Termijnen horen bij een regeling.** Een uiterste datum voor aangifte of
  betaling noem je alleen als die uit `shared/nl-fiscaal-kader.md` komt of uit
  een bron die de ondernemer heeft (het boekhoudpakket, de Belastingdienst).

---

## Voorbeeldbedragen in referentiebestanden

De referentiebestanden van de plugin bevatten veel voorbeeldbedragen. Het zijn
voorbeelden van vorm en toon, geen uitvoer. Bestanden die nog niet zijn
vertaald, kunnen nog `USD`-bedragen hebben; dat zijn voorbeelden, geen
standaard. De regel hierboven bepaalt wat een skill voor een echt bedrijf
geeft, niet wat een referentiebestand als illustratie laat zien.
