> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# HubSpot-scoring voor lead-triage

Veldnamen, scoringsgewichten en standaard-ICP.

---

## Velden om op te halen

| HubSpot-veld | Gebruikt voor |
|---|---|
| `firstname`, `lastname` | Weergave |
| `company` | Weergave. Meestal leeg: gebruik liever de `name` van het gekoppelde bedrijf, zie hieronder. |
| `email` | Ontvanger van de opvolgmail |
| `lifecyclestage` | Filter (Lead en MQL houden) |
| `hs_lead_status` | Filter (Unqualified eruit) plus beslissing bij gelijke stand |
| `hs_email_optout` | Filter: `true` betekent afgemeld voor mail; niet op de lijst |
| `jobtitle` | Beslissing bij gelijke stand op zeggenschap |
| `hs_buying_role` | Beslissing bij gelijke stand op zeggenschap |
| `num_associated_deals` | Beslissing bij gelijke stand: een lead met een deal eraan gaat voor een zonder |
| `hs_is_unworked` | Beslissing bij gelijke stand: `true` betekent dat nog niemand ermee bezig is geweest |
| `createdate` | Urgentie: leeftijd van de lead |
| `notes_last_updated` | Aftrek voor recentheid. HubSpot noemt dit "Last Activity Date". Er is geen `hs_last_activity_date` op het contactobject; zoek er niet naar. |
| `num_notes` | Voorfilter voor het ophalen van notities hieronder; een aantal alleen kan het trefwoordsignaal niet laten afgaan |
| `hs_sales_email_last_replied` | Betrokkenheid: antwoordsignaal |
| `hs_email_open` | Betrokkenheid: aantal keer geopend (alleen gebruiken als binnen 30 dagen) |
| `hs_analytics_last_visit_timestamp` | Betrokkenheid: websitebezoek |
| `num_contacted_notes` | Betrokkenheid: hoe vaak er contact is gezocht |

### De velden voor bedrijfsfit staan op het BEDRIJF, niet op het contact

`industry` en `numemployees` bestaan op het contactobject, maar zijn bijna nooit
ingevuld. De gevulde versies staan op het bedrijf dat aan het contact gekoppeld
is. Haal die op:

| BEDRIJFSveld | Gebruikt voor |
|---|---|
| `name` | Weergave: de echte bedrijfsnaam |
| `industry` | Bedrijfsfit |
| `numberofemployees` | Bedrijfsfit: exact aantal medewerkers |
| `hs_employee_range` | Bedrijfsfit: terugval als `numberofemployees` leeg is |

Haal per lead het gekoppelde bedrijf op en lees de fit daaruit. Val alleen terug
op `industry` / `numemployees` van het contact als er helemaal geen gekoppeld
bedrijf is.

### De verrijkingsstap: als er geen gekoppeld bedrijf is

Heeft geen enkele lead in een portal een gekoppeld bedrijf, dan scoort
bedrijfsfit overal 5 en draagt die dimensie niets bij. Met een koppeling voor
leadgegevens (Apollo of Clay, gelijkwaardig volgens
`../../../shared/connector-neutrality.md`) vul je het gat aan via het
maildomein van de lead in plaats van vlak te scoren:

1. Verzamel de leads zonder gekoppeld bedrijf met een zakelijk maildomein
   (sla gmail, outlook, hotmail, live, yahoo, icloud, ziggo, kpnmail, home.nl
   en dergelijke over; daar valt niets te verrijken).
2. **Noem het aantal en vraag het één keer.** Verrijken kost credits per rij.
   *"32 leads hebben geen bedrijf in het CRM. Ze verrijken via hun maildomein
   kost ongeveer 32 credits in Clay. Zal ik het doen?"* Voer het alleen uit na
   een ja voor deze ronde; bij nee geldt de ladder voor vlakke scores hieronder
   voor die rijen.
3. Verrijk per domein:
   - **Clay:** `find-and-enrich-company` per domein; lees branche en aantal
     medewerkers uit de teruggegeven bedrijfsgegevens. Werk in één keer via
     `find-and-enrich-list-of-contacts` als de koppeling dat voor de hele set
     aanbiedt.
   - **Apollo:** `apollo_organizations_enrich` per domein; lees `industry` en
     `estimated_num_employees`.
4. Scoor bedrijfsfit uit de verrijkte waarden met dezelfde tabel als bij een
   gekoppeld bedrijf. Markeer die rijen in de kanttekeningen als "fit uit
   verrijking".
5. **Schrijf de verrijkte velden vanuit deze skill nooit terug in het CRM.**
   Bied het daarna aan als opschoonronde in `crm-autopilot`, achter het
   goedkeuringsmoment daarvan, als de ondernemer de bedrijfsrecords wil laten
   aanmaken.

Zonder koppeling voor leadgegevens, of bij nee, blijft de ladder voor vlakke
scores staan. Verrijk alleen wat voor de score nodig is (AVG,
`../../../shared/personal-data.md`).

### Tekst van notities ophalen voor de urgentiecontrole

De urgentietrefwoorden staan in de *tekst* van notities, en notities zijn
engagements: ze komen nooit mee met het ophalen van contacteigenschappen.
`num_notes` zegt alleen dat er een notitie bestaat; het trefwoordsignaal van +15
kan pas afgaan als de tekst echt gelezen is.

Zo doe je het zonder de API te overspoelen:

1. Scoor eerst elke lead *zonder* het trefwoordsignaal (voorlopige score).
2. Haal gekoppelde notities alleen op voor de top van ongeveer 25 leads op
   voorlopige score, of voor elke lead met `num_notes` > 0 als minder dan 25
   leads notities hebben.
3. Haal ze op via de koppeling contact → notities en lees de tekst
   (`hs_note_body`). Eén pagina notities per lead, nieuwste eerst, is genoeg.
4. Zoek in de tekst naar de urgentietrefwoorden en herbereken met +15 waar een
   trefwoord raakt. Zeg in de kanttekeningen wanneer er notities waren die niet
   zijn opgehaald (boven de grens), in plaats van te beweren dat er niets in
   stond.

---

## Scoringsmodel (totaal 0 tot 100)

Vier dimensies, elk 0 tot 25. Optellen voor het totaal.

### Betrokkenheid (0 tot 25)
Tel alleen signalen van de laatste 30 dagen. Oudere signalen scoren 0.

| Signaal | Punten |
|---|---|
| Antwoord op mail in de laatste 14 dagen | +15 |
| Mail geopend in de laatste 7 dagen (geen antwoord) | +8 |
| Websitebezoek in de laatste 7 dagen | +5 |
| Meer dan 3 pogingen, geen antwoord | −5 |

### Bedrijfsfit (0 tot 25)
Standaard-ICP als de ondernemer er geen heeft genoemd: elke branche, 1 tot 50 medewerkers.

| Overeenkomst | Punten |
|---|---|
| Branche en grootte passen allebei bij het ICP | 25 |
| Grootte past, branche onbekend | 15 |
| Branche past, grootte onbekend | 12 |
| Geen van beide past, of beide onbekend | 5 |

### Urgentie (0 tot 25)

| Signaal | Punten |
|---|---|
| Notitie bevat "urgent", "spoed", "asap", "deadline", "budget rond" of "budget goedgekeurd" (vereist het ophalen van notities hierboven; `num_notes` alleen kan dit niet laten afgaan) | +15 |
| Lead is 7 tot 21 dagen oud (beste moment om op te volgen) | +10 |
| Lead is jonger dan 7 dagen | +5 |
| Lead is ouder dan 60 dagen | −5 |

### Aftrek voor recentheid (van het totaal af)

| Laatste activiteit | Aftrek |
|---|---|
| Minder dan 24 uur geleden | −25 |
| 1 tot 3 dagen geleden | −10 |
| 4 tot 7 dagen geleden | −5 |
| Meer dan 7 dagen geleden | 0 |

---

## Eigen ICP (tijdens het gebruik)

Noemt de ondernemer tijdens het gebruik een ICP ("focus op installatiebedrijven, 10 tot 100 medewerkers"), pas dat dan alleen voor die sessie toe.

---

## Als de scores vlak uitvallen

Een CRM zonder vastgelegde betrokkenheid scoort elke lead hetzelfde: tien leads,
tien keer een totaal van 0. Gelijke scores sorteren geeft een willekeurige
volgorde, en die als prioriteitenlijst presenteren is erger dan niets zeggen.

**Controleer dit voordat je een gerangschikte lijst toont.** Verschillen het
hoogste en laagste totaal minder dan 10 punten, dan heeft het model niets
onderscheiden. Zeg dat gewoon:

> *"Deze leads scoren bijna gelijk: je CRM heeft voor hen geen vastgelegde
> mails, gesprekken of websitebezoeken, dus de signalen voor betrokkenheid en
> fit zijn leeg. Hier staan ze op volgorde van wat het CRM wel weet."*

Orden dan volgens deze ladder in plaats van op totaal, en zeg dat erbij:

1. `hs_lead_status`: `NEW` voor `IN_PROGRESS` voor leeg
2. `hs_is_unworked` = `true`: nog niemand mee bezig geweest
3. `hs_buying_role`: eerst `DECISION_MAKER`, dan `CHAMPION`, dan de rest
4. `jobtitle`: woorden die op senioriteit wijzen (eigenaar, DGA, directeur,
   hoofd, manager, bedrijfsleider, en Engelse titels als Owner, Director, Head,
   Chief, VP)
5. `num_associated_deals` ≥ 1: er hangt al een deal aan
6. `createdate`: nieuwste eerst

**Presenteer de volgorde van de ladder nooit als score.** Toon het als "op
volgorde van CRM-signaal" en laat de kolom met scores helemaal weg, zodat de
ondernemer geen precisie leest die er niet is.
