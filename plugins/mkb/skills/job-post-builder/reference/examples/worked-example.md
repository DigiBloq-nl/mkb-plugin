> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Uitgewerkt voorbeeld: senior productmanager

Alle namen en bedragen zijn verzonnen.

## Invoer

Bericht van de ondernemer:
> "We zoeken een senior productmanager voor ons betaalteam. Die wordt verantwoordelijk
> voor de roadmap van onze afrekenstraat. We willen 5+ jaar ervaring als PM, het liefst
> met een achtergrond in fintech of betalingen. Thuiswerken kan, Utrecht heeft de voorkeur.
> Salaris € 5.800 tot € 6.700 bruto per maand, exclusief vakantiegeld, 40 uur. Drie
> rondes: kennismaking met de recruiter, een verdiepend gesprek met de leidinggevende, en
> een panel met twee senior PM's. Stuur het aanbod straks via DocuSign."

---

## Fase 1: wat Claude eruit haalt

| Veld | Waarde |
|---|---|
| Functienaam | Senior productmanager |
| Team en functiegebied | Betaalteam |
| Belangrijkste taken | Verantwoordelijk voor de roadmap van de afrekenstraat |
| Harde eisen | 5+ jaar ervaring als PM |
| Pluspunten | Achtergrond in fintech of betalingen |
| Werkplek | Thuiswerken mogelijk, Utrecht heeft de voorkeur |
| Uren | 40 per week |
| Salaris | € 5.800 tot € 6.700 bruto per maand, exclusief vakantiegeld |
| Procedure | 3 rondes: recruiter, verdieping met leidinggevende, panel van 2 senior PM's |
| Versturen aanbod | DocuSign |

Claude bevestigt en stelt precies één vraag:
> "Helder: een wervingspakket voor een senior PM in het betaalteam, € 5.800 tot € 6.700
> bruto per maand, thuiswerken mogelijk, voorkeur Utrecht. Eén vraag voordat ik begin:
> heb je een bestaande vacaturetekst of een sjabloon voor de aanbiedingsbrief dat ik als
> basis moet gebruiken, of bouw ik vanaf nul? En geldt er een cao?"

---

## Verwachte uitvoer

### `Senior-PM-Vacature.docx`

Opbouw volgens `../job-post-structure.md`:

1. **Opening**: waarom de functie er nu is: het betaalteam laat de afrekenstraat groeien
   en zoekt iemand die de roadmap van begin tot eind in handen neemt.
2. **Over het bedrijf**: 3 tot 4 zinnen (Claude vraagt het of haalt het uit de context; verzint niets).
3. **Over de functie**: hoe succes er na 12 maanden uitziet: een snellere, betrouwbaardere
   afrekenstraat met een meetbaar hogere conversie.
4. **Wat je gaat doen**: 5 tot 6 punten, beginnend met een werkwoord (bijvoorbeeld "Je
   bent verantwoordelijk voor de roadmap van de afrekenstraat, van onderzoek tot lancering...").
5. **Wat we zoeken**: vereist: 5+ jaar ervaring als PM, vlot met data, sterk op schrift.
   Gewenst: ervaring in fintech of betalingen.
6. **Wat we bieden**: € 5.800 tot € 6.700 bruto per maand bij 40 uur, exclusief vakantiegeld.
7. **Zo solliciteer je**: één zin, met de AVG-regel over het bewaren van gegevens.

Functienaam genderneutraal. Doellengte: 500 tot 650 woorden.

---

### `Senior-PM-Gespreksleidraad.docx`

Opbouw volgens `../interview-guide-structure.md`:

- **Samenvatting van de functie**: één alinea die de gesprekspartners herinnert aan wat ze beoordelen.
- **Overzicht van de rondes**: 3 rondes, met gesprekspartner en competentie.
- **Ronde 1: kennismaking met de recruiter**: communicatie, basisgeschiktheid, praktische
  zaken. Vragen over de loopbaan en praktische punten (salarisverwachting binnen de
  geplaatste schaal, startdatum, thuiswerkplek).
- **Ronde 2: verdieping met de leidinggevende**: eigenaarschap van de roadmap, kennis van
  betalingen, prioriteren onder beperkingen. 5 tot 6 gedragsvragen, 2 tot 3 doorvragen elk.
- **Ronde 3: panel met senior PM's**: verdeeld over de twee panelleden. Panellid A
  beoordeelt productoordeel (hoe ze afwegingen maken); panellid B beoordeelt samenwerking
  over afdelingen heen (hoe ze werken met ontwikkeling en design). De vragen zijn vooraf
  verdeeld, zodat de kandidaat niet twee keer hetzelfde wordt gevraagd.
- **Beoordelingsschaal**: ankers 1/3/5 geschreven voor een PM in betalingen (niet
  algemeen). Voorbeeld voor "Eigenaarschap": 5 = zag uit zichzelf een foutpatroon in de
  afrekenstraat dat niemand had gevraagd te volgen, loste het op, legde het vast voor het team.
- **Leidraad voor het nagesprek**: gesprekspartners delen hun scores vóór de discussie;
  richt het gesprek op uiteenlopende scores.
- **Cv-criteria** voor `hiring-screener`: harde eisen, belangrijk (gewogen tot 100), pluspunten.

---

### `Senior-PM-Aanbiedingsbrief.docx`

Op basis van `../offer-letter-template.md`. Ingevuld waar gegevens er zijn:

| Veld | Waarde |
|---|---|
| `<FUNCTIENAAM>` | Senior productmanager |
| `<ARBEIDSDUUR>` | 40 uur per week |
| `<SALARIS>` | `€ 5.800 tot € 6.700 bruto per maand: exact bedrag bevestigen vóór verzending` |
| `<VOLLEDIGE NAAM KANDIDAAT>` | Leeg gelaten |
| `<BEOOGDE STARTDATUM>` | Leeg gelaten |
| `<PROEFTIJD>` | Leeg gelaten: door jurist of HR te bepalen |
| `<CAO>` | Leeg gelaten tot de ondernemer antwoordt |
| `<VERVALDATUM AANBOD>` | Leeg gelaten |
| Regel over juridische controle | Opgenomen |

---

## Fase 6: verwachte browserroute

Naam en mailadres van de kandidaat zijn aan het eind van fase 5 gevraagd, vóór de browser opengaat.

1. Claude gaat naar `https://app.docusign.com` en controleert of de ondernemer is ingelogd.
2. Klikt op "Start" en "Send an Envelope".
3. Uploadt `Senior-PM-Aanbiedingsbrief.docx`.
4. Voegt de kandidaat toe als Signer, met de al bekende naam en het mailadres; voegt de ondernemer toe als CC als die dat wil.
5. Zet het onderwerp: `Aanbod: Senior productmanager bij [Bedrijfsnaam]`.
6. Voegt een kort bericht van twee regels toe.
7. Plaatst de velden Signature en Date Signed op de aanvaardingsregel.
8. Slaat op als concept; verstuurt NIET.
9. Geeft de URL van het concept terug en vraagt de ondernemer te controleren voordat die Verzenden bevestigt.

**Geslaagd als:** de ondernemer de URL van het concept opent, de handtekening op de juiste
plek ziet, en met één klik kan versturen. De status van de envelop blijft "Draft" tot de
ondernemer iets doet.
