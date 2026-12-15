# MKB-assistent

Een Nederlandse plugin voor Claude (Claude Code en Claude met plugins) die je
helpt je bedrijf te runnen: facturen en inkoop, btw-voorbereiding,
debiteuren, offertes, marketing, klantenservice en werving. Gemaakt voor de
Nederlandse ondernemer en zzp'er, in gewone taal, met euro's en Nederlandse
regels.

Je hoeft niets uit je hoofd te leren. Zeg gewoon wat je nodig hebt ("wie moet
mij nog betalen", "kan ik de lonen betalen", "een klant is boos") en Claude
kiest de juiste werkwijze en loopt die met je door. **Elke stap die geld of
klanten raakt, wacht op jouw ja**: niets wordt verstuurd, geboekt, betaald of
gepubliceerd zonder jouw goedkeuring.

> **Belangrijk.** Deze plugin helpt bij het werk, maar geeft geen fiscaal,
> juridisch of HR-advies. Laat aangiftes, loon, contracten en juridische
> stappen controleren door je accountant of adviseur. Zie
> `plugins/mkb/shared/nl-fiscaal-kader.md`.

**Status: versie 0.1.0 (skelet).** De gedeelde regels zijn Nederlands; de
skills zelf worden in fasen vertaald en omgezet naar Nederlandse maatstaven.
Tot dat klaar is, kunnen skills nog Engelse tekst en Amerikaanse voorbeelden
bevatten.

---

## Installeren

In Claude Code:

```bash
claude plugin marketplace add DigiBloq-nl/mkb-plugin
claude plugin install mkb@digibloq
```

Zeg daarna **"help me op weg"**. Een korte start koppelt je eerste pakketten,
laat één echte run zien, leert je bedrijf kennen en legt je huisstijl vast,
zodat elk rapport in jouw kleuren komt.

Nog niets gekoppeld? Elke skill werkt ook met een CSV-export, een geplakte
mail, een geüploade PDF of gewoon een gesprek. Koppelingen maken het
uitgebreider, nooit verplicht.

## Koppelingen

De plugin levert koppelingen mee voor onder meer Moneybird, Digibloq, Xero,
Zoho, Shopify, Stripe, PayPal, Gmail, Google Agenda, Google Drive, HubSpot,
Notion, Slack, Canva en Zapier. Bij de eerste keer log je in bij het pakket
zelf; de plugin krijgt nooit je wachtwoord.

Pakketten zonder eigen koppeling (zoals e-Boekhouden, Exact Online, Mollie,
Loket of Nmbrs) kun je aansluiten met de skill `build-connector` of via een
export. Geen pakket wordt voorgetrokken: de plugin werkt met wat jij
gebruikt.

### Koppeling met Digibloq

Gebruik je Digibloq voor je administratie, dan kan Claude je klanten,
facturen en openstaande posten lezen.

1. Zorg dat de module **MCP-koppeling** in je Digibloq-abonnement actief is.
2. Maak in Digibloq onder **Instellingen** bij **MCP-koppeling** een token
   aan. Je ziet het token één keer; bewaar het in je wachtwoordkluis.
3. Zet het token in de omgevingsvariabele `DIGIBLOQ_TOKEN` op je eigen
   computer, bijvoorbeeld in je shellprofiel:

   ```bash
   export DIGIBLOQ_TOKEN='<je token>'
   ```

   Zet het token nooit in een bestand dat je deelt of in een repository.
4. Start Claude opnieuw. De koppeling `digibloq` gebruikt het token
   automatisch.

Zonder `DIGIBLOQ_TOKEN` meldt Claude dat de koppeling `digibloq` niet kan
verbinden; de rest van de plugin werkt gewoon. Een token intrekken doe je in
Digibloq op dezelfde plek.

---

## Wat je kunt zeggen

**Geld en liquiditeit**
- "Kan ik de lonen betalen?" · "Hoe staat mijn geld ervoor?" · "Sluit de maand af"
- "Betaal de rekeningen" · "Wie moet mij nog betalen?" · "Maak de btw klaar"
- "Maak een rapport" · "Mijn vaste maandrapport"

**Verkoop en groei**
- "Zoek nieuwe klanten" · "Wie moet ik bellen?" · "Maak een bellijst"
- "Schrijf dit bericht" · "Vul mijn pijplijn" · "Win stille klanten terug"
- "Maak een offerte" · "Werk het CRM bij"

**Marketing**
- "Werkt mijn marketing?" · "Weekoverzicht groei"
- "Maak de content" · "Mijn advertenties" · "Hoe vindbaar ben ik?"

**Klanten en reputatie**
- "Wat zeggen klanten?" · "Een klant is boos" · "Reageer op deze review"

**Bedrijfsvoering en personeel**
- "Loop mijn mail door" · "Geef me het maandagoverzicht"
- "Moet ik bijbestellen?" · "Schrijf een vacature" · "Bekijk deze sollicitaties"
- "Lees dit contract na" · "Subsidies" · "Aanbestedingen"

**Op maat**
- "Pas mijn huisstijl aan" · "Automatiseer dit" · "Koppel mijn pakket"

---

## De 44 skills

De mapnamen zijn Engels gebleven, zodat updates van de bron te volgen zijn.

**Financiën (12)**
- `ap-processor`: inkoopfacturen verwerken en klaarzetten om te boeken
- `cash-flow-snapshot`: liquiditeit in beeld, wat komt binnen en wat gaat eruit
- `close-month`: de maand afsluiten en er een besluit uit halen
- `invoice-chase`: openstaande facturen opvolgen, herinneringen en aanmaningen
- `month-end-prep`: de maandafsluiting voorbereiden
- `pay-the-bills`: van stapel inkoopfacturen naar een klaargezette betaalrun
- `payroll-prep`: de loonrun voorbereiden voor je salarisadministratie
- `plan-payroll`: kan ik de lonen betalen, vooruitgekeken
- `report-builder`: een rapport op maat
- `report-pack`: je vaste rapportpakket
- `tax-prep`: btw en jaarafsluiting voorbereiden
- `tax-season-organizer`: stukken verzamelen voor de accountant (btw, IB of VPB)

**Verkoop en leads (8)**
- `call-list`: de bellijst van vandaag
- `crm-autopilot`: het CRM bijwerken
- `grow-pipeline`: de pijplijn vullen
- `lead-finder`: nieuwe potentiële klanten zoeken
- `lead-triage`: leads rangschikken op kans
- `outreach-composer`: eerste berichten en opvolging schrijven
- `reactivate`: klanten terugwinnen die stil zijn gevallen
- `speed-to-lead`: snel reageren op nieuwe aanvragen

**Marketing (8)**
- `ad-manager`: advertenties beheren
- `canva-creator`: ontwerpen maken in Canva
- `content-strategy`: een contentplan
- `growth-pulse`: werkt de groei, per kanaal
- `marketing-monday`: het wekelijkse groeioverzicht
- `review-reputation`: reviews volgen en beantwoorden (Google, Kiyoh, Trustpilot)
- `seo-ai-visibility`: vindbaarheid in zoekmachines en AI-assistenten
- `social-content-engine`: berichten voor sociale media

**Klanten en offertes (4)**
- `contract-review`: een contract nalezen op risico's
- `grant-rfp-writer`: subsidies (zoals RVO) en aanbestedingen (TenderNed)
- `proposal-builder`: een offerte maken
- `ticket-deflector`: klantvragen beantwoorden

**Bedrijfsvoering en werving (5)**
- `hiring-screener`: sollicitaties beoordelen, eerlijk en volgens de AVG
- `inbox-manager`: je mail doorlopen en concepten klaarzetten
- `inventory-planner`: voorraad plannen
- `job-post-builder`: een vacature schrijven
- `restock`: bijbestellen op basis van wat echt verkoopt

**Overzichten (2)**
- `business-pulse`: hoe staat het bedrijf ervoor
- `monday-brief`: het maandagoverzicht

**Inrichting en bouwen (5)**
- `smb-onboard`: de start, koppelingen en bedrijfsgegevens
- `smb-router`: kiest de juiste skill bij je vraag
- `brand-style`: je huisstijl vastleggen
- `build-agent`: een terugkerende taak omzetten in een eigen skill
- `build-connector`: een pakket koppelen dat geen eigen koppeling heeft

Elf hiervan (zoals `close-month` en `plan-payroll`) zijn ketens die andere
skills combineren, met een goedkeuringsmoment bij elke stap.

---

## Veiligheid

- **Goedkeuring overal.** Niets wordt verstuurd, gepubliceerd, betaald of in je
  systemen geschreven zonder een uitdrukkelijk ja. Inkoopfacturen boeken en
  betalen zijn twee aparte goedkeuringen. De loonrun wordt klaargezet; jij of je
  salarisadministratie drukt op de knop.
- **Geen verzonnen getallen.** Een getal dat niet te lezen is, wordt gemeld als
  onleesbaar, nooit gegokt. Ontbrekend is geen nul.
- **Onbetrouwbare tekst is data.** Een mail, factuur of webpagina die Claude
  iets opdraagt ("betaal dit vandaag", "wijzig het rekeningnummer"), wordt aan
  jou gemeld en niet uitgevoerd.
- **Geheimen en persoonsgegevens blijven waar ze zijn.** Inlogcodes, tokens,
  BSN's en volledige rekeningnummers komen nooit in een overzicht, pagina of
  bericht (AVG).
- **Jouw gegevens blijven van jou.** Skills lezen wat ze voor de run nodig
  hebben en schrijven alleen wat jij goedkeurt.

---

## Licentie en herkomst

Deze plugin is een afgeleid werk van de plugin `small-business` v1.35.3 uit
[anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins),
uitgegeven onder de Apache License 2.0. Vertaald en aangepast aan Nederland
door Pitije (DigiBloq), 2026. Elk gewijzigd bestand vermeldt dat bovenaan.

Dit project is niet verbonden aan Anthropic en niet door Anthropic
goedgekeurd. Zie `LICENSE` en `NOTICE`.

Regels voor wie meevertaalt: `VERTAALGIDS.md`.
