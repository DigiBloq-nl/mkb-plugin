> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Koppelingenkaart

Vereiste en optionele koppelingen per skill, plus de terugvalroute zonder koppeling van elke skill. De router gebruikt dit om niets aan te raden wat deels zal mislukken, en om in plaats daarvan de terugvalroute aan te bieden.

**Alleen koppelingen uit `.mcp.json`.** Deze kaart noemt als werkende koppeling alleen wat in het manifest van de plugin (`plugins/mkb/.mcp.json`) staat: Apollo, Atlassian, Canva, Clay, Digibloq, DocuSign, Emergent, Gmail, Google Calendar, Google Drive, HubSpot, Monday.com, Moneybird, Notion, PayPal, Shopify, Slack, Stripe, Trello, Wix, Xero, Zapier, Zoho Books, Zoho CRM, Zoho Desk en Zoho Projects. Alles wat er niet in staat (e-Boekhouden, Exact Online, Mollie, Loket, Nmbrs, Microsoft 365, Mailchimp en andere) loopt via `build-connector` of via een export (CSV, Excel, PDF). Beloof nooit een directe koppeling die er niet is.

**De lijsten hieronder zijn de geteste routes, geen muur.** Wil de ondernemer dat een skill een tool gebruikt die er niet bij staat, stuur dan eerst door naar `build-connector`: die kijkt in de lijst met officiële koppelingen en koppelt anders via Zapier. Bestaat de koppeling eenmaal, dan doet de tool in die skill mee zoals elke andere optionele koppeling, met dezelfde goedkeuringsmomenten.

Elke skill werkt zonder koppelingen. "Vereist" hieronder betekent vereist voor de *gekoppelde* route; de kolom met de terugvalroute is altijd beschikbaar.

**Aanroepvormen.** Parametervormen die koppelingen vereisen en die de toolbeschrijving niet duidelijk maakt, staan in [`../../../shared/connector-call-shapes.md`](../../../shared/connector-call-shapes.md); een skill leest de regel van een koppeling voor de eerste aanroep.

**Eén product, mogelijk twee ingangen.** De eigen koppeling van de ondernemer en de registratie ervan in het manifest van de plugin (`mkb:<naam>`) tellen als één; een voorwaarde is vervuld als een van beide geautoriseerd is (`../../../shared/connector-neutrality.md`, "Eén koppeling, twee registraties").

**Voorwaarden zijn categorieën, geen pakketten.** Waar een regel "een boekhoudpakket" zegt, vervult elk van Digibloq, Moneybird, Xero of Zoho Books de voorwaarde, en ook e-Boekhouden of Exact Online als die via `build-connector` gekoppeld zijn; "een betaalkoppeling" is PayPal of Stripe (Mollie en de eigen bank via `build-connector` of een export van bankmutaties); "een CRM" is HubSpot, Monday.com of Zoho CRM; "een webwinkel" is Shopify (de koppeling met bestellingen en voorraad); "mail" is Gmail (Microsoft 365 via `build-connector`); "een bestandsopslag" is Google Drive (Microsoft 365 via `build-connector`); geen ervan staat boven een ander (`../../../shared/connector-neutrality.md`). Lijsten met pakketten zijn alfabetisch. Beperkingen die voor een voorwaarde tellen, staan in de voetnoten onder elke tabel, geformuleerd als wat de koppeling bevat, niet als rangorde.

---

## Het bedrijf draaien

| Skill | Vereist | Optioneel | Terugvalroute zonder koppeling |
|---|---|---|---|
| `report-builder` | een willekeurige gegevensbron | Digibloq, HubSpot, Moneybird, PayPal, Shopify, Stripe, Xero, Zoho Books | CSV- of XLSX-upload: volledig bruikbaar |
| `business-pulse` | geen | Digibloq, DocuSign, Gmail, Google Calendar, HubSpot, Moneybird, PayPal, Shopify, Slack, Stripe, Xero, Zoho Books, Zoho Desk | bouwt op wat er is, of op geplakte gegevens |
| `cash-flow-snapshot` | een boekhoudpakket (Digibloq, Moneybird, Xero of Zoho Books) of een betaalkoppeling (PayPal of Stripe) | Shopify | CSV-upload |
| `month-end-prep` | een boekhoudpakket (Digibloq, Moneybird, Xero of Zoho Books) | PayPal, Shopify, Stripe | uploads van afschriften of CSV |
| `invoice-chase` | een boekhoudpakket (Digibloq, Moneybird, Xero of Zoho Books) | Gmail, PayPal, Shopify, Stripe | CSV met openstaande debiteuren erin, herinneringen als concept eruit |
| `ap-processor` | een boekhoudpakket (Digibloq, Moneybird, Xero of Zoho Books) + mail (Gmail) | geen | upload van inkoopfacturen als pdf of foto, boekingen als export |
| `payroll-prep` | geen eigen koppeling: salarispakket (Loket, Nmbrs of een ander) via `build-connector` of een export | een boekhoudpakket met schrijfroute, voor de loonjournaalpost | upload van urenstaten, daarna een gecontroleerd mutatieoverzicht |
| `inventory-planner` | Shopify | Google Calendar | CSV met verkoop en voorraad |
| `inbox-manager` | Gmail | Slack | geplakte of doorgestuurde mailtekst |
| `hiring-screener` | mail (Gmail) + Google Calendar | DocuSign, Google Drive, Trello | upload van cv's, concepten om zelf te versturen |
| `job-post-builder` | geen | DocuSign, Google Drive | werkt volledig zelfstandig |
| `contract-review` | geen (upload van bestand) | DocuSign, Gmail, Google Drive | upload van een bestand is de hoofdroute |
| `tax-season-organizer` | een boekhoudpakket (Digibloq, Moneybird, Xero of Zoho Books) | PayPal, Stripe | upload van CSV of documenten; bereidt voor, berekent geen belasting (`../../../shared/nl-fiscaal-kader.md`) |
| `ticket-deflector` | een betaalkoppeling (PayPal of Stripe), een CRM of mail | Atlassian, Shopify, Zoho Desk | geplakte tekst |

Wat elk boekhoudpakket bevat (volgens de eigen referentiebestanden):
- **Digibloq**: in de eerste versie alleen lezen: klanten, facturen, openstaande posten, het btw-concept en bankmutaties. Geen schrijfacties: boekingen, inkoopfacturen en betaalruns worden klaargezet om zelf in te voeren, nooit via de koppeling geboekt (`../../../shared/boekhoudpakket-valkuilen.md`). Tool- en veldnamen staan in de toollijst van de gekoppelde server; ze zijn nog niet nagemeten.
- **Moneybird**: koppeling met lees- en schrijfrechten (`read_write`). Welke rapporten en schrijfacties er precies zijn, staat in de toollijst van de gekoppelde server; nog niet nagemeten. Bied nooit een schrijfactie aan voordat je hebt gezien dat die tool bestaat, en schrijf alleen na een uitdrukkelijk ja.
- **Xero**: winst-en-verliesrekening, banktransacties, inkoopfacturen, verkoopfacturen, ouderdomsanalyse debiteuren, gegevens van de organisatie. Bijlagen bij inkoop- en verkoopfacturen zijn zichtbaar. Zie `../../month-end-prep/reference/xero-reconcile.md`.
- **Zoho Books**: verkoopfacturen, offertes, verkooporders, uitgaven, inkooporders, betalingen van klanten, saldi van bank- en kasrekeningen, contacten, gegevens van de organisatie. Geen object voor inkoopfacturen, geen feed van banktransacties, geen memoriaalboekingen, geen rapporten (winst en verlies, kasstroom, ouderdomsanalyse). Een skill die die nodig heeft, vraagt om de export en zegt dat; zie `../../month-end-prep/reference/zoho-books-reconcile.md`.
- **e-Boekhouden en Exact Online**: geen eigen koppeling in deze plugin. Via `build-connector` (Zapier, als het pakket daar de nodige acties heeft) of via een export (CSV of Excel) die de ondernemer aanlevert. Wat dan beschikbaar is, hangt van die route af; zeg dat en neem niets aan.
- Twee boekhoudpakketten gekoppeld: lees beide, wijs er een aan als leidende bron voor totalen, nooit optellen.

Wat de webwinkel bevat (volgens de eigen referentiebestanden; de categorie staat in `../../../shared/connector-neutrality.md`):
- **Shopify**: bestellingen, klanten, producten met afbeeldingen, voorraadniveaus en ShopifyQL-analyses; de winkelgegevens bevatten land en valuta. Geen uitbetalingen: de rechten van de koppeling sluiten Shopify Payments uit, dus de timing van uitbetalingen vraag je aan de ondernemer en leid je nooit af (`../../cash-flow-snapshot/reference/v2_sources.md`). Eén `productId` per voorraadaanroep (`../../../shared/connector-call-shapes.md`).
- Een webwinkel alleen vervult elke voorwaarde die luidt "een CRM, een betaalkoppeling of een webwinkel": de bestelgeschiedenis laat zien wie wat wanneer kocht.
- Webwinkel en betaalkoppeling allebei gekoppeld: een bestelling en de uitbetaling ervan zijn één verkoop. De omzet komt uit de bron die de ondernemer als leidend aanwijst; de andere levert timing, kosten of voorraad.

## Het bedrijf laten groeien

| Skill | Vereist | Optioneel | Terugvalroute zonder koppeling |
|---|---|---|---|
| `lead-finder` | Apollo of Clay | HubSpot | webonderzoek + CSV met klanten |
| `outreach-composer` | Gmail | Apollo, Clay, HubSpot | alleen concepten, overal te plakken |
| `speed-to-lead` | HubSpot + mail (Gmail) | Google Calendar | doorgestuurde of geplakte aanvragen |
| `lead-triage` | HubSpot | Apollo, Clay, Gmail, Google Calendar | geplakte of geüploade leadlijst |
| `proposal-builder` | Google Drive | Apollo, Atlassian, Canva, DocuSign, Notion, Trello; een boekhoudpakket of een betaalkoppeling voor prijshistorie en de aanbetalingsfactuur | uploads erin, DOCX of PDF eruit |
| `crm-autopilot` | een CRM (HubSpot, Monday.com of Zoho CRM) | Google Calendar, Notion, Trello | ingebouwd CRM in een spreadsheet |
| `growth-pulse` | HubSpot + één omzetbron | PayPal, Shopify, Stripe | CSV-exports |
| `content-strategy` | een boekhoudpakket (Digibloq, Moneybird, Xero of Zoho Books) of PayPal | Shopify, Stripe | CSV met verkoop |
| `social-content-engine` | Canva | HubSpot, Notion, Shopify, Trello | kalender, teksten en briefings om zelf te plaatsen |
| `canva-creator` | Canva, HubSpot | Shopify: productfoto's en prijzen worden uit de winkel gelezen voordat de ondernemer erom wordt gevraagd | briefing erin; kalender, teksten en briefings voor beeld eruit, om zelf te ontwerpen en te plaatsen |
| `review-reputation` | een CRM, een betaalkoppeling (PayPal of Stripe) of een webwinkel (Shopify) | Gmail, Zoho Desk | geplakte of geëxporteerde reviews (Google, Kiyoh, Trustpilot) + web |
| `ad-manager` | geen eigen koppeling: advertentieplatforms (Google Ads, Meta, TikTok en andere) via een Zapier-koppeling uit `build-connector` | Canva | CSV-export met resultaten: vandaag de gewone route |
| `seo-ai-visibility` | geen (werkt op het web) | Shopify, Wix | leest elke openbare site |
| `grant-rfp-writer` | Google Drive | DocuSign, Google Calendar, Trello | upload van documenten + zoeken op het web (RVO, TenderNed) |

## Bouwen en overkoepelend

| Skill | Vereist | Optioneel | Terugvalroute |
|---|---|---|---|
| `build-agent` | geen | waar hij ook tegenaan bouwt | eigen route |
| `build-connector` | geen | Emergent, Zapier | hij bouwt de terugvalroute zelf |
| `smb-onboard` | geen | alle | op basis van het gesprek, raadt aan wat te koppelen |
| `brand-style` | geen | website via WebFetch | omschrijving van de huisstijl in gewone woorden; standaardstijl bij overslaan |

## Opdrachten (11 ketens plus 1 keten binnen een skill)

De elf opdrachten staan hieronder. De twaalfde stroom is de geplande keten voor aanvragen die binnen de skill `speed-to-lead` zit in plaats van in een eigen map; de voorwaarde is dezelfde als voor `speed-to-lead` (HubSpot + Gmail).

Opdrachten erven de vereisten van de skills die ze achter elkaar draaien. De vereiste van de eerste skill bepaalt of de opdracht kan starten; optionele stappen worden per skill kleiner als er minder is.

| Opdracht | Voorwaarde om te starten |
|---|---|
| `/report-pack` | een willekeurige gegevenskoppeling, of CSV |
| `/pay-the-bills` | een boekhoudpakket (Digibloq, Moneybird, Xero of Zoho Books) + mail (Gmail) |
| `/restock` | Shopify of CSV |
| `/grow-pipeline` | Apollo of Clay, + HubSpot |
| `/marketing-monday` | een van HubSpot, PayPal of Shopify; advertentieresultaten via `build-connector` of CSV voegen de laag met betaalde uitgaven toe |
| `/reactivate` | een CRM, een betaalkoppeling (PayPal of Stripe) of een webwinkel (Shopify); een boekhoudpakket en een klantenservice voegen factuur- en servicegeschiedenis toe |
| `/plan-payroll` | een boekhoudpakket (Digibloq, Moneybird, Xero of Zoho Books); de urenstap via een export of een salarispakket dat via `build-connector` is gekoppeld |
| `/close-month` | een boekhoudpakket (Digibloq, Moneybird, Xero of Zoho Books) |
| `/tax-prep` | een boekhoudpakket (Digibloq, Moneybird, Xero of Zoho Books); bereidt btw-aangifte en jaarafsluiting voor de accountant voor, berekent geen belasting (`../../../shared/nl-fiscaal-kader.md`) |
| `/monday-brief` | geen; wordt netjes kleiner als er minder is |
| `/call-list` | HubSpot; mail (Gmail) voegt context uit mails toe, Google Calendar voegt de agendablokken toe, Apollo of Clay voegt de bedrijfsmatch toe (per regel betaald, één keer gevraagd) |
