> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Uitvoersjabloon

Dit is de vaste opbouw van elke pols. Verander de volgorde van de onderdelen niet. Laat een onderdeel alleen weg als de koppeling ervan geen gegevens gaf; laat nooit een lege kop staan.

Variabelen tussen `{{dubbele accolades}}` zijn plaatshouders; vervang ze door berekende waarden. Pijlen: ▲ omhoog, ▼ omlaag, ▬ gelijk (minder dan 1% verschil). Zet altijd het verschil achter de pijl.

`{{€}}` staat voor de valuta van het bedrijf uit het blok `## Business context` (`../../../shared/currency-and-locale.md`). Bij `EUR` is dat het euroteken met een spatie: `€ 1.234`. Factureert het bedrijf in een andere valuta, gebruik dan de ISO-code (`USD 1.234`, `GBP 1.234`).

---

```markdown
# Bedrijfspols: {{dag dd maand jjjj, bijvoorbeeld maandag 14 december 2026}}

**Totaal: {{🟢|🟡|🔴}} {{statusregel, bijvoorbeeld "Genoeg geld op de bank, één factuur te laat vraagt aandacht."}}**

## Samenvatting

- {{Belangrijkste feit met een getal, bijvoorbeeld "Banksaldo € 84k, € 6k lager dan vorige week: twee grote leveranciers betaald."}}
- {{Tweede, bijvoorbeeld "€ 3.400 van Bakkerij De Linde is 47 dagen te laat, geen reactie sinds 12 maart."}}
- {{Derde, bijvoorbeeld "Pijplijn € 128k gewogen; twee deals zijn deze week stilgevallen."}}

---

## 💰 Geld en financiën: {{🟢|🟡|🔴}}

- **Banksaldo**: {{€}} {{SALDO}} ({{▲|▼|▬}} {{€}} {{VERSCHIL}} t.o.v. vorige week)
- **Omzet deze maand**: {{€}} {{MTD}} tegenover {{€}} {{VORIGE_MTD}} vorige maand ({{▲|▼|▬}} {{PCT}}%)
- **Openstaande debiteuren**: {{€}} {{DEBITEUREN_TOTAAL}} over {{N}} open facturen

**Ouderdomsanalyse debiteuren**
- 0-30 dagen: {{€}} {{DEB_0_30}}
- 31-60 dagen: {{€}} {{DEB_31_60}} {{🟡 als niet nul}}
- 61 dagen en meer: {{€}} {{DEB_61}} {{🔴 als niet nul}}

**Meer dan 30 dagen te laat**
- {{klant}}: {{€}} {{bedrag}} ({{dagen}} dagen te laat)
- {{klant}}: {{€}} {{bedrag}} ({{dagen}} dagen)

---

## 📈 Omzet en verkoop: {{🟢|🟡|🔴}}

- **Ontvangsten afgelopen 7 dagen**: {{€}} {{ONTVANGSTEN}} ({{▲|▼|▬}} {{PCT}}% t.o.v. de 7 dagen daarvoor)
- **PayPal**: {{€}} {{PAYPAL_TOTAAL}} | **Stripe**: {{€}} {{STRIPE_TOTAAL}} {{weglaten wat niet gekoppeld is}}

**Opvallende betalingen**
- {{bedrag}}: {{tegenpartij}}: {{status: mislukt, lopend of groot}}
- {{of "Geen opvallende betalingen deze week."}}

---

## 🔮 Pijplijn: {{🟢|🟡|🔴}}

- **Gewogen pijplijn**: {{€}} {{GEWOGEN}} ({{▲|▼|▬}} {{€}} {{VERSCHIL}} t.o.v. vorige week)
- **Dekking tegenover doel**: {{RATIO}} keer het maanddoel {{🟢|🟡|🔴}}
- **Gewonnen deze week**: {{€}} {{GEWONNEN}} over {{N}} deals
- **Nieuwe deals**: {{N}} ({{€}} {{TOTAAL}})

**Deals die aandacht nodig hebben**
- {{dealnaam}}: {{fase}}: {{waarom: stilgevallen, verschoven of vastgelopen}}
- {{of "Deze week geen deals gemeld."}}

---

## 📅 Deze week

- {{Afspraak of deadline: externe partij, waarom het ertoe doet}}
- {{Afspraak of deadline}}
- {{Afspraak of deadline}}
{{Hooguit 3 tot 5 punten. Laat interne agendaruis weg.}}

---

## ✉️ Aandachtslijst

- {{afzender of bron}}: {{samenvatting in één regel van wat aandacht nodig heeft}}
- {{afzender of bron}}: {{samenvatting}}
{{Of: "Geen dringende draadjes gevonden." Zet dat er uitdrukkelijk bij, zodat de ondernemer weet dat de controle is gedaan.}}

---

## ⚠️ Prioriteit 1

{{Eén concreet ding om vandaag te doen. Noem bedragen, mensen en deadlines.
Niet "kijk naar de kasstroom", maar "De factuur van € 4.200 aan
Installatiebedrijf Van Dam is 23 dagen te laat. Bel vandaag de contactpersoon
die in de factuur of het CRM staat." Telefoonnummers en namen komen uit een
bron; verzin ze nooit.}}

---

## Bijlage

**Periode**: {{datumbereik, dd-mm-jjjj t/m dd-mm-jjjj}}

**Opgehaalde bronnen**: {{lijst met koppelingen die gegevens gaven}}

**Niet beschikbare bronnen**: {{lijst met reden, bijvoorbeeld "Gmail: aanmeldfout" of "Zoho Desk: niet gekoppeld"}}

**Gebruikte grenzen**: {{noem grenzen met een TODO die nog op de startwaarde staan}}
```

---

## Opmaakregels

1. **Bedragen**: in de valuta van het bedrijf, Nederlandse notatie: `€ 43k` voor duizenden, `€ 1,2 mln` voor miljoenen, `€ 3.400` voor exacte bedragen. Geen overbodige decimalen; een andere valuta krijgt de ISO-code.
2. **Percentages**: één decimaal voor trends (bijvoorbeeld "▲ 8,3%"), hele getallen elders.
3. **Datums**: in lopende tekst leesbaar volgens de Nederlandse gewoonte ("14 apr", "14 april 2026" of `14-04-2026`; `../../../shared/currency-and-locale.md`); ISO in metadata en bestandsnamen ("2026-04-14").
4. **Spatie na de pijl**: `▲ € 2k`, niet `▲€ 2k`.
5. **Lengte**: mik op één pagina, hooguit twee. Wordt een onderdeel te lang, schrijf dan strakker.
