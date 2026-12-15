> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Gegevensbronnen

Welke tool van welke koppeling elk onderdeel van de pols voedt. **Doe alle aanroepen in één parallelle ronde**; haal niet een voor een op.

## Geld en financiën (het boekhoudpakket)

Het boekhoudpakket dat gekoppeld is, voedt dit onderdeel: Digibloq, Moneybird, Xero of Zoho Books, gelijkwaardig (`../../../shared/connector-neutrality.md`). e-Boekhouden en Exact Online doen mee als ze via `build-connector` gekoppeld zijn of als de ondernemer een export aanlevert. De tabellen hieronder geven per pakket dezelfde kerncijfers. Bedragen staan in de valuta van het bedrijf (`../../../shared/currency-and-locale.md`); de grenzen gelden in die valuta.

Voor elk pakket gelden de valkuilen uit `../../../shared/boekhoudpakket-valkuilen.md`: lees kosten, marge en ouderdomsbakken uit de regels, nooit uit een samenvattend totaal.

**Omgaan met de toestand van het pakket**: geeft de aanroep voor het banksaldo een fout, een leeg antwoord of "niet gekoppeld", zet dan het hele onderdeel Geld op "n.v.t.: boekhoudpakket niet beschikbaar" (met de naam van het pakket) en ga door. Niet opnieuw proberen.

### Digibloq

De Digibloq-koppeling is in de eerste versie alleen-lezen: klanten, facturen, openstaande posten, het btw-concept en bankmutaties. Gebruik de tools die de toollijst van de gekoppelde server geeft; de tool- en veldnamen staan hier bewust niet, omdat ze nog niet zijn nagemeten.

| Kerncijfer | Bron | Opmerkingen |
|---|---|---|
| Banksaldo | bankmutaties | Saldo per vandaag; verschil met vorige week als de mutaties dat toelaten |
| Omzet deze maand | facturen in de periode | Gefactureerde omzet, tenzij de koppeling een resultatenrekening geeft; zeg welke |
| Openstaande debiteuren | openstaande posten | Alleen open en onbetaald |
| Ouderdomsanalyse, te late facturen | openstaande posten | Groepeer zelf op dagen na de vervaldatum: 0-30, 31-60, 61 en meer; noem klant, bedrag en dagen te laat |

### Moneybird

Gebruik de tools die de Moneybird-koppeling in de toollijst geeft. Voor Moneybird zijn nog geen valkuilen in aanroepvorm vastgesteld (`../../../shared/connector-call-shapes.md`); controleer veldnamen in het eerste antwoord in plaats van ze aan te nemen. Werkt de ondernemer met meer administraties, kies dan de administratie volgens `../../../shared/tenant-scope.md`.

| Kerncijfer | Bron | Opmerkingen |
|---|---|---|
| Banksaldo | financiële rekeningen en mutaties | Saldo per vandaag; verschil met vorige week als beschikbaar |
| Omzet deze maand | verkoopfacturen in de periode, of een rapport als de koppeling dat geeft | Deze maand tegenover vorige maand; zeg welke bron |
| Openstaande debiteuren | verkoopfacturen met status open of te laat | Openstaand bedrag optellen |
| Ouderdomsanalyse, te late facturen | verkoopfacturen met vervaldatum in het verleden | Zelf in bakken verdelen; noem klant, bedrag en dagen te laat |

### Xero

| Kerncijfer | Tool | Opmerkingen |
|---|---|---|
| Banksaldo | `get_cash_position` | Saldo per vandaag |
| Omzet deze maand, trend resultatenrekening | `get_profit_and_loss` | Deze maand tegenover vorige |
| Debiteuren, ouderdomsanalyse, te laat | `get_aged_receivables` | Noem klant, bedrag en dagen te laat. (`get_contacts_and_receivables` is in de Xero-server verouderd; roep die niet aan) |

### Zoho Books

Elke aanroep neemt `organization_id` uit `list_organizations`.

| Kerncijfer | Tool | Opmerkingen |
|---|---|---|
| Banksaldo | `list_bank_accounts` met `filter_by=Status.Active` | Tel `current_balance` op over bank- en kasrekeningen (`bcy_balance` is hetzelfde getal in de basisvaluta). Er is geen historie, dus het verschil met vorige week komt uit de opgeslagen waarde van de vorige pols of vervalt |
| Omzet deze maand | `list_invoices` met `date_start`/`date_end` voor de maand en `response_option=3` | Geeft het aantal en het opgetelde `total`; gefactureerde omzet, geen resultatenrekening, en dat zeg je. Zoho Books heeft geen rapport voor winst en verlies in de koppeling |
| Openstaande debiteuren | `list_invoices` met `status=unpaid` en `response_option=3` | Opgeteld `balance` |
| Ouderdomsanalyse, te late facturen | `list_invoices` met `status=overdue`, gesorteerd op `due_date` | Elk record heeft `due_days` ("Overdue by 323 days"), `customer_name`, `balance`, `email`; verdeel zelf in bakken op vervaldatum |

Zoho Desk is een aparte koppeling met een eigen organisatie-ID; die voedt het onderdeel klantenservice hieronder, niet dit.

## Omzet en verkoop (PayPal, Stripe)

| Kerncijfer | Tool | Opmerkingen |
|---|---|---|
| Ontvangsten afgelopen 7 dagen | PayPal-transacties | Tel afgeronde ontvangsten in de periode op |
| Verkooptrend | PayPal-transacties | Deze 7 dagen tegenover de 7 dagen daarvoor; bereken het verschil |
| Mislukte of lopende betalingen | PayPal-transacties | Meld alles boven 200 (valuta van het bedrijf; `thresholds.md`) |
| Omzet Stripe | Stripe `list_invoices` (als gekoppeld) | Betaalde facturen in de periode |
| Mislukte betalingen Stripe | Stripe API lezen: charges of payment intents (als gekoppeld) | Mislukte betalingen in de periode; meld alles boven 200 (valuta van het bedrijf) |
| Geschillen Stripe | Stripe API lezen: disputes (als gekoppeld) | Elk geschil dat in de periode is geopend, gaat met naam naar de aandachtslijst |

Gebruik de betaalkoppelingen die er zijn. Zijn PayPal en Stripe allebei gekoppeld, geef dan het totaal en per bron. Mollie en bankmutaties van de eigen bank komen alleen binnen via `build-connector` of een export.

## Pijplijn (HubSpot)

| Kerncijfer | Tool | Opmerkingen |
|---|---|---|
| Pijplijn per fase | `search_crm_objects` met type=deals (`get_crm_objects` vraagt expliciete ID's; zie `../../../shared/connector-call-shapes.md`) | Groepeer per dealfase; tel het bedrag op |
| Deals gewonnen deze week | `search_crm_objects` | Filter closedate in de periode, fase = closed-won |
| Stilgevallen deals | `search_crm_objects` | Filter `notes_last_updated` langer dan 7 dagen geleden, open fase. Dat is in HubSpot de "Last Activity Date" van een deal; een eigenschap `hs_last_activity_date` of `hs_lastactivitydate` bestaat niet |
| Nieuwe leads deze week | `search_crm_objects` | Filter createdate in de periode |
| Vastgelopen of verschoven deals | `search_crm_objects` | Open deals met closedate voor vandaag |

## Afspraken (Google Calendar)

| Kerncijfer | Tool | Opmerkingen |
|---|---|---|
| Belangrijkste punten deze week | `list_events` | Filter op de huidige week (maandag tot en met zondag); toon afspraken met klanten, deadlines, belangrijke blokken |
| Komende 7 dagen | `list_events` | Vooruitkijkend; licht alles met externe partijen uit |

## Aandachtslijst (Gmail)

| Kerncijfer | Tool | Opmerkingen |
|---|---|---|
| Dringende draadjes | `search_threads` | Zoekopdracht: `is:important OR is:starred` in de afgelopen 7 dagen |
| Escalaties van klanten | `search_threads` | Zoekopdracht: woorden als "klacht", "escalatie", "opzeggen", "terugbetaling", "dringend" (en "complaint", "cancel", "refund", "urgent" als klanten in het Engels mailen) in de afgelopen 7 dagen |
| Verzoeken met een deadline | `search_threads` | Zoekopdracht: `is:unread` plus woorden als "deadline", "z.s.m.", "vandaag", "ASAP" |

Zie ook `../../../shared/gmail-inbox-traps.md`.

**Terugval Gmail**: geeft de Gmail-aanroep een fout (aanmelding hapert), sla de Aandachtslijst dan stil over en zet "Gmail niet beschikbaar" in de bijlage. Toon de fout niet in de pols zelf.

## Interne signalen (Slack)

| Kerncijfer | Tool | Opmerkingen |
|---|---|---|
| Dringende draadjes | Slack zoeken (als gekoppeld) | Draadjes met @vermeldingen of tekenen van urgentie in kanalen die voor de ondernemer van belang zijn |
| Actiepunten | Slack zoeken | Berichten die aan de ondernemer gericht zijn of gemarkeerd zijn om op te volgen |

Elk onderdeel hieronder volgt dezelfde regel: alleen opnemen als de koppeling beschikbaar is; anders het hele onderdeel weglaten.

## Webwinkel (Shopify, als gekoppeld)

| Kerncijfer | Tool | Opmerkingen |
|---|---|---|
| Bestellingen, omzet, verkooptrend | `list-orders`, `run-analytics-query` | Deze 7 dagen tegenover de 7 daarvoor |
| Problemen met verzenden | `list-orders` gefilterd op niet verzonden na de beloofde termijn | Bestellingen met naam naar de aandachtslijst |

## Handtekeningen (DocuSign, als gekoppeld)

| Kerncijfer | Tool | Opmerkingen |
|---|---|---|
| Niet ondertekende documenten | `getEnvelopes` gefilterd op status verzonden | Meld alles wat langer dan 3 dagen niet is ondertekend, met naam |

## Klantenservice (Zoho Desk, als gekoppeld)

| Kerncijfer | Tool | Opmerkingen |
|---|---|---|
| Open tickets, escalaties | `getTickets` (`status`, `priority`, `sortBy=recentThread`) / `getTicketsMetrics` | Tel de open tickets; meld alles wat langer dan 48 uur niet is opgelost en alles met prioriteit High, met naam. `getTickets` weigert een parameter `include`; vraag extra velden op met `fields` |

## Zonder eigen koppeling

Salarisadministratie (Loket, Nmbrs of de accountant), Mollie, de eigen bank en Microsoft 365 hebben in deze plugin geen koppeling. Zijn ze via `build-connector` gekoppeld, dan leveren ze hun deel aan het passende onderdeel (de volgende loonrun als grootste uitgave van de week, ontvangsten, mail). Anders laat je ze weg; noem ze niet als ontbrekend.

## Risicoscan

Draai deze naast het ophalen van de kerncijfers; wacht niet tot die klaar zijn.

| Risico | Bron | Wanneer melden |
|---|---|---|
| Te late debiteuren | Facturen of ouderdomsanalyse uit het boekhoudpakket | Vervaldatum meer dan 30 dagen geleden, onbetaald |
| Stilgevallen deals | HubSpot | Open deal, 7 dagen of langer geen activiteit |
| Verschoven deals | HubSpot | Open deal, sluitdatum in het verleden |
| Dringende maildraadjes | Gmail | `is:important` of woorden die op een escalatie wijzen |
| Mislukte betalingen | PayPal, Stripe | Mislukt of lopend boven 200 (valuta van het bedrijf) |
| Nieuw geschil | Stripe, PayPal | Elk geschil dat in de periode is geopend, staat altijd op de aandachtslijst |
| Document wacht op handtekening | DocuSign | Verzonden document langer dan 3 dagen niet ondertekend |

## Parallel werken

Alles hierboven gaat in één ronde toolaanroepen. Een volledige pols is meestal 8 tot 15 parallelle aanroepen. Geeft er een een fout, dan gaan de andere gewoon door en staat de mislukte bron onderaan de pols onder "Niet beschikbare bronnen".
