---
name: call-list
description: Maakt de bellijst voor vandaag. Laat lead-triage de vijf leads rangschikken die het meest de moeite waard zijn om te bellen, haalt gesprekspunten uit de mailgeschiedenis, blokt tijd in de agenda en zet opvolgmails klaar. Gebruik bij "bellijst", "wie moet ik vandaag bellen", "top vijf om vandaag te bellen", "blok tijd om te bellen" of "wie bel ik eerst". Wil de ondernemer alleen leads gescoord of gerangschikt zien zonder agendablokken, ga dan direct naar lead-triage. Accepteert optioneel een aantal en een datum.
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

Voer de prioritering van leads uit. Doorzoek de pijplijn, rangschik op urgentie en kans, haal de relevante mailcontext op en maak de ondernemer klaar om te bellen.

Argumenten:
- `--n` (standaard: `5`): aantal leads om te tonen (1 tot 10)
- `--date` (standaard: vandaag): datum waarvoor de bellijst is (`JJJJ-MM-DD`)

## Stap 1: pijplijn doorzoeken (lead-triage)

Volg de werkwijze van de skill `lead-triage` voor het ophalen en scoren. Die skill beheert de lijst met HubSpot-velden, het model met vier dimensies, het ophalen van urgentie uit notities, de bewaking tegen vlakke scores en de verrijking (met Apollo of Clay gekoppeld: bedrijfsfit voor leads zonder bedrijf in het CRM; dat kost credits, dus lead-triage vraagt één keer naar de kosten. Geef die vraag door aan de ondernemer en beantwoord hem niet zelf). Bouw daar hier niets van opnieuw. Haal daarna per overgebleven lead de mailthreads op uit Gmail (laatste 3 mails per contact) voor de gesprekspunten.

**Bellen mag niet zomaar iedereen.** Haal contacten met een afmelding, bezwaar of markering "niet benaderen" uit de lijst, en bel consumenten alleen met toestemming of als ze (oud-)klant zijn. Bedrijven bellen mag op basis van gerechtvaardigd belang, met de mogelijkheid om bezwaar te maken. De regels staan in `../outreach-composer/reference/koude-acquisitie.md`.

## Stap 2: rangschikken en de top N kiezen

Neem de rangschikking van lead-triage en kies de top `--n`: altijd precies `--n` als er zoveel leads zijn, ongeacht de grootte van de pijplijn. Bij gelijke stand gaan leads met een onbeantwoord inkomend signaal voor. Meldt lead-triage vlakke scores, toon dan de volgorde op basis van CRM-feiten en zeg dat erbij.

Maak per gekozen lead een belkaart:

```
{Rang}. {Naam contact}, {Bedrijf}
Deal: € {bedrag} | Fase: {fase} | Laatste contact: {X dagen geleden}
Signaal: {meest recente activiteit}
Grondslag: {klant / oud-klant / toestemming / gerechtvaardigd belang (bedrijf) / onbekend}

GESPREKSPUNTEN
• {punt uit mail- of dealcontext}
• {punt uit mail- of dealcontext}
• {open vraag om te stellen}

DOEL VAN DIT GESPREK: {één zin: naar de volgende fase / opnieuw contact / afsluiten}
```

Staat de deal in een andere valuta dan de euro, toon dan de valutacode uit het CRM en reken niet zelf om (`../../shared/currency-and-locale.md`). Is het bedrag leeg, schrijf dan "geen bedrag" en geen € 0 (`../../shared/absent-is-not-zero.md`).

## Stap 3: agendablok

Bied per lead op de lijst aan om 20 minuten te blokken in de agenda van de ondernemer op de gekozen datum.

Toon de voorgestelde afspraken:
```
{tijdvak}: Bellen {Naam contact} ({Bedrijf})
```

Tijden in 24-uursnotatie, tijdzone Europe/Amsterdam tenzij de ondernemer iets anders heeft opgegeven. Wacht tot de ondernemer bevestigt welke gesprekken geblokt moeten worden voordat je afspraken aanmaakt.

## Stap 4: opvolgmails klaarzetten

Zet voor elke lead met een onbeantwoorde mail van meer dan 3 dagen oud een korte opvolgmail klaar:
```
Onderwerp: Re: {onderwerp van de thread}

Hoi {voornaam},

{Eén zin die verwijst naar het eerdere gesprek}. {Eén zin met een duidelijke volgende stap of vraag}.

{Afsluiting}
```

Gebruik de aanhef en afsluiting uit het schrijfstijlprofiel (`../../shared/voice-profile.md`): "Hoi", "Beste", je of u, zoals de ondernemer het zelf doet.

## Als een koppeling niet werkt

Is HubSpot niet bereikbaar, stop dan en zeg het tegen de ondernemer: leadscoring heeft CRM-gegevens nodig. Is Gmail niet bereikbaar, sla dan de mailcontext in stap 1 en de opvolgmails in stap 4 over en meld in de uitvoer "Mail niet gekoppeld: mailcontext en opvolgmails overgeslagen"; het agendablok in stap 3 gaat gewoon door. Is Google Calendar niet bereikbaar, sla het agendablok over en meld het. Is de koppeling voor leadgegevens niet bereikbaar of wil de ondernemer de credits niet uitgeven, dan blijft de bedrijfsfit vlak voor leads zonder bedrijf in het CRM. Zeg dat in de uitvoer, in plaats van de volgorde te presenteren alsof hij op fit is gerangschikt.

## Goedkeuringsmomenten

- **Verstuur nooit automatisch mail.** Toon concepten alleen ter goedkeuring.
- **Maak nooit agendablokken zonder bevestiging van de ondernemer.** Toon eerst de voorgestelde lijst.
- **Pas nooit automatisch de dealfase in HubSpot aan.**

## Uitvoer

Toon de gerangschikte bellijst met gesprekspunten. Toon daarna de voorgestelde agendablokken en vraag om bevestiging. Toon daarna de opvolgmails en vraag welke verstuurd mogen worden.

Naast de samenvatting in de chat (nooit in plaats daarvan) maak je de lijst als BELLIJST-pagina in de huisstijl (`../../shared/artifact-style.md`): iets wat de ondernemer uitprint en gebruikt tijdens het bellen. Printvriendelijke regels, één per lead, elk met het doel van het gesprek en twee of drie korte gesprekspunten, plus een lege regel voor de uitkomst. Dit is een werkblad, geen overzichtsscherm: geen kengetaltegels, geen grafieken.

## Afsluitend aanbod

Sluit af met één regel over wat er is gemaakt, en daarna de meest relevante volgende stap met de triggerzin: meestal "schrijf deze mail" (`outreach-composer`) voor de leads die beter een mail dan een telefoontje krijgen. Hooguit twee andere: "vul mijn pijplijn" (`/grow-pipeline`) of "werk het CRM bij" (`crm-autopilot`). Maximaal drie, en sla over wat de ondernemer eerder in deze sessie heeft afgewezen.

## Een tool gebruiken die hier niet staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de ondernemer dat deze werkwijze een tool gebruikt die niet gekoppeld of genoemd is, bied dan `build-connector` aan: die kijkt eerst in de koppelingenlijst en koppelt anders via Zapier, nooit met zelfgebouwde code tegen een kale API. Zodra de koppeling bestaat, doet de tool mee als elke andere optionele koppeling, met dezelfde goedkeuringsmomenten.
