---
name: lead-triage
version: 0.1.1
description: >
  Scoort binnenkomende HubSpot-leads op betrokkenheid, bedrijfsfit en
  urgentiesignalen, rangschikt de leads die vandaag een telefoontje waard zijn
  met gesprekspunten, zet opvolgmails klaar en stelt belmomenten in de agenda
  voor die de ondernemer kan boeken. Gebruik als de ondernemer leads wil
  prioriteren, scoren of rangschikken, vraagt "wie moet ik eerst bellen",
  "welke leads zijn het warmst" of "hoe staat mijn pijplijn ervoor". Wil hij
  de gerangschikte leads omgezet zien in een bellijst met tijd geblokt in de
  agenda, ga dan naar /call-list, dat deze skill eerst uitvoert en daarna de
  tijd boekt.
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Leads prioriteren

## Snel aan de slag

Haal binnenkomende leads op uit HubSpot, scoor ze en toon een gerangschikte bellijst met gesprekspunten. Zet opvolgmails klaar en stelt agendamomenten voor; verstuurt of boekt nooit iets zonder goedkeuring van de ondernemer.

```
Gebruiker: "prioriteer mijn leads"
→ Contacten ophalen: lifecycle stage Lead of MQL, status ≠ Unqualified, geen afmelding
→ Elke lead scoren op betrokkenheid, bedrijfsfit, urgentie, recentheid
→ Gerangschikte lijst teruggeven (lengte past zich aan) met gesprekspunten
→ Aanbieden om opvolgmails klaar te zetten en belmomenten voor te stellen
```

## Werkwijze

1. **Leads ophalen uit HubSpot.** Haal contacten op met `lifecyclestage` = `Lead` of `MQL` en `hs_lead_status` ≠ `Unqualified`. Gebruik de veldenlijst in [reference/hubspot-scoring.md](reference/hubspot-scoring.md). Is HubSpot niet beschikbaar (niet geïnstalleerd, niet gekoppeld of met fouten), stop dan niet. Zeg het gewoon en volg het pad "Geen HubSpot?" onderaan dit bestand: vraag om een CSV-export of een ruwe geplakte lijst, en scoor die.
   - **Controle op een lege portal.** Levert het ophalen nul contacten op in welke lifecycle stage dan ook, dan is de portal leeg en niet verkeerd gefilterd. Zeg dat in één regel, bied de eigen inrichting van HubSpot aan (`manage_onboarding`, actie `SET_GOAL`) of het pad "Geen HubSpot?", en ga geen lifecycle stages analyseren in een portal waar niets in staat. Het aantal is de toets: `get_user_details` geeft een vlag `onboarded` terug, maar een portal kan `onboarded: false` melden en toch honderden contacten bevatten, dus de vlag alleen beslist dit nooit.
   - **Afmeldingen eruit.** Contacten met een afmelding voor mail (`hs_email_optout` = true) of een bezwaar of "niet benaderen" in de notities komen niet op de bellijst. Tel ze en meld het aantal in één regel. Zie `../outreach-composer/reference/koude-acquisitie.md`.

2. **Vraag door als de vraag onduidelijk is.** Zei de gebruiker alleen "pijplijn" zonder meer, vraag dan: *"Kort overzicht van de pijplijn (dealfases en totale waarde) of een geprioriteerde bellijst?"* en ga daarna de goede kant op. Scoor geen leads op alleen het woord "pijplijn".

3. **Scoor elke lead.** Pas het model met vier dimensies toe uit [reference/hubspot-scoring.md](reference/hubspot-scoring.md):
   - **Betrokkenheid**: antwoorden op mail, geopende mails, websitebezoek in HubSpot (alleen de laatste 30 dagen)
   - **Bedrijfsfit**: branche en aantal medewerkers tegenover het ideale klantprofiel (ICP) van de ondernemer (standaard: elke branche, 1 tot 50 medewerkers). Lees deze uit het bedrijf dat aan de lead gekoppeld is, niet uit het contactrecord; zie de scoringsreferentie. Hebben leads geen gekoppeld bedrijf en is een koppeling voor leadgegevens (Apollo of Clay) actief, dan vult de verrijkingsstap in de scoringsreferentie branche en grootte aan op basis van het maildomein van de lead. Dat kost credits: zeg hoeveel rijen verrijkt zouden worden en wat dat kost, en voer het alleen uit na een ja van de ondernemer voor deze ronde. Niets wat verrijkt is, wordt vanuit hier terug in het CRM geschreven.
   - **Urgentie**: leeftijd van de lead, tijd in de huidige fase, notities met "urgent / spoed / asap / deadline / budget rond / budget goedgekeurd". De controle op trefwoorden vereist dat je de tekst van de notities echt ophaalt via de koppeling contact → notities; volg het deel "Tekst van notities ophalen" in de scoringsreferentie. Het aantal notities alleen kan hem niet laten afgaan.
   - **Aftrek voor recentheid**: trek punten af als de laatste activiteit minder dan 24 uur geleden was (vandaag al contact gehad)

   **Controleer daarna of de scores echt uit elkaar liggen.** Verschillen de hoogste en laagste totaalscore minder dan 10 punten, dan heeft het CRM geen signaal om op te rangschikken. Presenteer de volgorde dan niet als rangschikking: volg het pad voor vlakke scores in de scoringsreferentie, zeg gewoon dat de signalen leeg zijn, en orden op CRM-feiten. Een valse rangschikking laat de ondernemer de verkeerde persoon bellen.

4. **Maak de gerangschikte lijst.** Sorteer aflopend op totaalscore. Pas de lengte aan het aantal aan:
   - 10 leads of minder: toon alles
   - 11 tot 30 leads: toon de top 5
   - meer dan 30 leads: toon de top 8

   Per lead: naam, bedrijf, score, gesprekspunt van één alinea, samenvatting van de laatste activiteit, en of bellen mag (bedrijf, of consument met toestemming of klantrelatie). Zijn alle betrokkenheidssignalen ouder dan 30 dagen, meld dan: *"De signalen zijn oud: benader dit als koude acquisitie."*

5. **Bied opvolgmails aan.** Vraag: *"Zal ik voor een paar hiervan een opvolgmail klaarzetten?"* Zo ja, schrijf per gekozen lead één mail in de stem van de ondernemer volgens [het gedeelde schrijfstijlprofiel](../../shared/voice-profile.md). Staat daar nog geen profiel, volg dan de instructie "Als er geen voorbeeld is": vraag om drie mails waar de ondernemer tevreden over was; weigert hij, schrijf dan eenvoudig en neutraal en zeg dat de concepten niet in zijn stem zijn. Verzin nooit een persoonlijkheid. Toon de concepten; verstuur niets. Is Gmail niet beschikbaar, geef de concepten dan in de chat als onderwerp plus tekst om te plakken; dat is een volledig resultaat.

6. **Maak het prioriteringsoverzicht als pagina.** Na het korte antwoord in de chat (nooit in plaats daarvan) bouw je een HTML-pagina in de huisstijl (`../../shared/artifact-style.md`): een gerangschikte tabel met de totaalscore van elke lead in monospace, een urgentielabel per rij (goed / let op / kritiek), en een regel met gesprekspunten onder elke lead. Is het pad voor vlakke scores gebruikt, zeg dat dan op de pagina en maak de labels neutraal van kleur.

7. **Bied belmomenten aan.** Vraag: *"Zal ik voor een paar hiervan belmomenten voorstellen?"* Zo ja, zoek in Google Calendar naar vrije blokken van 30 minuten in de komende twee werkdagen (vermijd momenten binnen 15 minuten van een bestaande afspraak). Stel per lead twee opties voor, in 24-uursnotatie. Maak nooit afspraken zonder uitdrukkelijke goedkeuring van de ondernemer. Is de agenda niet beschikbaar, vraag de ondernemer dan om twee of drie momenten die hij kan aanbieden en gebruik die in plaats van tijden te verzinnen.

## Goedkeuringsmomenten

- **Verstuur nooit een mail.** Alleen concepten; de ondernemer verstuurt vanuit zijn eigen inbox.
- **Maak nooit agenda-afspraken voordat de gebruiker ze goedkeurt.**
- **Wijzig nooit de lifecycle stage en markeer een lead nooit als Unqualified**, tenzij de ondernemer daar uitdrukkelijk om vraagt.
- **Neem nooit contacten met lifecycle `Customer` of `Evangelist` op** in de leadlijst.
- **Neem nooit contacten met een afmelding of bezwaar op** in de bellijst.
- **Komen er nul leads door het filter**, leg dan uit waarom en bied aan te kijken welke lifecycle stages in gebruik zijn. Verzin geen lijst.

## Referentie

- [reference/hubspot-scoring.md](reference/hubspot-scoring.md): HubSpot-veldnamen, scoringsgewichten, standaard-ICP
- [reference/gotchas.md](reference/gotchas.md): randgevallen: oude gegevens, nul leads, "pijplijn" verduidelijken, klanten die ertussen zitten
- [reference/examples/happy-path-triage.md](reference/examples/happy-path-triage.md): uitgewerkte uitvoer voor een lijst van 7 leads met concept en voorstel voor belmomenten

## Afsluitend aanbod

Sluit af met één regel over wat de prioritering heeft opgeleverd, en daarna de meest relevante volgende stap met de triggerzin: meestal "bellijst" (`/call-list`) om agendablokken rond de rangschikking te zetten. Hooguit twee andere als ze passen: "schrijf deze mail" (`outreach-composer`) of "werk het CRM bij" (`crm-autopilot`). Nooit meer dan drie, en bied nooit opnieuw aan wat de ondernemer deze sessie al heeft afgewezen.

## Geen HubSpot?

Plak of upload de leadlijst: een CSV-export of zelfs een ruwe lijst werkt. Scoren en gesprekspunten gaan hetzelfde; de gerangschikte bellijst komt terug in de chat plus een bestand, in plaats van in het CRM. Zoho CRM werkt ook als koppeling; zie `../../shared/crm-of-record.md` voor de veldentabel.

## Een tool gebruiken die hier niet staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de ondernemer dat deze werkwijze een tool gebruikt die niet gekoppeld of genoemd is, bied dan `build-connector` aan: die kijkt eerst in de koppelingenlijst en koppelt anders via Zapier, nooit met zelfgebouwde code tegen een kale API. Zodra de koppeling bestaat, doet de tool mee als elke andere optionele koppeling, met dezelfde goedkeuringsmomenten.
