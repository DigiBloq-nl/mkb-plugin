> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Bronnen

Eén verplichte ruggengraat; al het andere verdiept haar. De skill werkt op dag
één, ook als er helemaal niets gekoppeld is.

| Bron | Status | Wat het geeft |
|---|---|---|
| Een CRM (HubSpot, Monday.com, Zoho CRM; Salesforce via `build-connector`), een betaalkoppeling (PayPal, Stripe) **of** een webwinkel (Shopify, Wix) | Verplicht: één uit een van de drie groepen | Tickets en feedback; geschillen en terugbetalingen; of bestelhistorie (wie kocht wat en wanneer) plus lever- en terugbetaalpatronen |
| Helpdesk (Zoho Desk) | Optioneel | Tickets per klant, prioriteit en status: klachten in de eigen woorden van de klant |
| Gmail | Optioneel | Klacht- en lovende taal in mailwisselingen |
| Onderzoek op het web | Altijd beschikbaar | Openbaar zichtbare reviews op Google, Kiyoh, Trustpilot, Facebook |
| Geplakte of geëxporteerde reviews | Altijd beschikbaar | De beste bron die er is, met datums en scores |

---

## Openbare reviews

**Voorkeur: een export.** Een aantal reviewplatforms laat de ondernemer zijn
reviews downloaden (voor Google Bedrijfsprofiel kan dat bijvoorbeeld via Google
Takeout; bij Kiyoh en Trustpilot kijk je in het dashboard van het bedrijf of het
abonnement een export heeft). Een export bevat score, datum, naam van de reviewer
en de volledige tekst, en ook reviews die de openbare pagina wegpagineert. Vraag
er de eerste keer dat deze skill draait om; het kost de ondernemer een paar
minuten en maakt elke volgende run beter.

**Uitweg: wat zichtbaar is op het web.** Haal de openbare reviewpagina's van het
bedrijf op en lees wat er verschijnt. Dat is echt nuttig en echt onvolledig:
pagina's kappen af, pagineren en wisselen de volgorde. Zeg dat in het onderdeel
Bronnen, in plaats van een gedeeltelijke ophaling als volledig te presenteren.

**Ook goed: geplakte tekst.** De ondernemer plakt reviews in de chat. Label ze
`[Review]` zoals elke andere bron en gebruik ze.

Tel bij het tellen nooit een gemiddelde over bronnen heen op. Het gemiddelde op
Google en het gemiddelde op Kiyoh zijn verschillende getallen over verschillende
groepen, en Kiyoh gebruikt een schaal van 10 waar Google er een van 5 gebruikt.
Een ondernemer die een vermengd getal tegen een klant herhaalt, zit ernaast.

---

## Geschillen en tickets

**Geschillen in PayPal.** Haal geschillen op die in de periode zijn geopend.
PayPal remt flink af bij brede periodes. Stop bij de eerste limietfout, noteer
`PayPal: afgeremd, niet meegenomen` bij Bronnen en ga door. Probeer het niet
stilletjes opnieuw; stel in plaats daarvan een smallere periode voor.

**Geschillen en terugbetalingen in Stripe.** `GET /v1/disputes` aangemaakt in de
periode (via `stripe_api_read`), met `reason` en `status`; `GET /v1/refunds` voor
dezelfde periode, want een reeks terugbetalingen bij één product is een thema
voordat het een review is. De `evidence_details.due_by` van een geschil is een
uiterste datum: zet elk openstaand geschil in de lijst "doe deze drie dingen".

**Tickets en feedback in HubSpot.** Haal openstaande en recent gesloten tickets
op, plus eventuele ingezonden feedback. Nul tickets is een normale toestand voor
een nieuw of klein portaal: noteer `HubSpot-tickets: 0` en ga door. Meld alleen
een probleem met de koppeling als de authenticatie zelf mislukt.

**Tickets in Zoho Desk.** `getTickets` voor de periode (`receivedInDays` 30 of
90, passend bij de periode; sorteer op `recentThread`), daarna `getThreads` op de
tickets waarvan het onderwerp als klacht leest, voor het letterlijke citaat.
`getTicketsMetrics` geeft de aantallen open, te laat en in de wacht voor de kop.
Openstaande tickets met prioriteit High horen in de telling van geschillen en
tickets, niet alleen in de lijst met thema's. `getTickets` weigert een parameter
`include`; vraag extra velden op met `fields`.

---

## Mail

Doorzoek de periode op mailwisselingen met klacht- en lovende taal. Beginlijst,
bewust breed, in het Nederlands en het Engels omdat klanten beide gebruiken:

```
terugbetalen  geld terug  annuleren  opzeggen  ontevreden  probleem  teleurgesteld
kapot  te laat  traag  verkeerd  ontbreekt  nooit meer  duurde eeuwen  klacht
bedankt  top  aanrader  super geholpen
refund  cancel  unhappy  problem  disappointed  never again  thank you  recommend
```

Klanten gebruiken zelden het woord "teleurgesteld". Ze schrijven "duurde eeuwen"
en "nooit meer". Te veel meenemen kost hier weinig, omdat het eruit halen van
thema's de ruis filtert; een smalle lijst trefwoorden verliest zonder melding
hele thema's.

Neem de onderwerpregel en één of twee zinnen in de eigen woorden van de klant
over: genoeg om later letterlijk te citeren. Neem geen adres, telefoonnummer of
rekeningnummer over (`../../../shared/personal-data.md`).

---

## Shopify

Behandeld in `churn-signals.md`. Kort gezegd: bestellingen, levertijden en
terugbetalingen, gelezen als gedrag in plaats van mening.

---

## Melden wat je kreeg

Elke run eindigt met een eerlijk blok Bronnen. Aantallen, en mislukkingen bij naam:

```
Opgehaalde bronnen: 28-04 t/m 27-07

  Google-reviews (export)       14
  Kiyoh (web, gedeeltelijk)      6   pagina toont alleen de meest recente
  Stripe-geschillen              3
  Stripe-terugbetalingen         7
  HubSpot-tickets                0
  Zoho Desk-tickets             12   waarvan 2 open, prioriteit High
  Gmail-wisselingen             11
  Shopify-bestellingen         182
```

Noem op elke regel de koppeling die echt is gelezen (het voorbeeld hierboven is
een bedrijf met Stripe en Zoho Desk; een bedrijf met PayPal en HubSpot noemt die).
De toelichting achter een regel telt even zwaar als de getallen. Een bron die
ontbreekt, ziet er precies zo uit als een bron zonder slecht nieuws, tenzij hij
bij naam genoemd wordt.
