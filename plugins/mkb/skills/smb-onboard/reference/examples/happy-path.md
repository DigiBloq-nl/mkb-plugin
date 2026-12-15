> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Voorbeeld zonder haperingen: eigenaar van een winkel, eerste sessie

Alle namen en bedragen in dit voorbeeld zijn verzonnen.

## Uitgangssituatie

- **Ondernemer:** Marieke, eigenaar van een ijzerwarenwinkel met 3 parttimers
- **Soort sessie:** eerste sessie ("help me op weg")
- **Koppelingen bij de start:** geen

---

## Gesprek

**Claude:** Welkom! Ik loop met je door de inrichting. Dat duurt ongeveer 15 minuten, en daarna weet ik genoeg van je bedrijf om je direct te kunnen helpen. Zullen we?

**Marieke:** Prima.

**Claude:** Waar loop je dagelijks het meest tegenaan: geldzaken, klanten bijhouden, planning, of iets anders?

**Marieke:** Mijn geld. Ik weet pas aan het eind van de maand hoe ik ervoor sta, en dan is het te laat.

**Claude:** Dat hoor ik het vaakst. Laten we met je boekhouding beginnen. Welk pakket gebruik je?

**Marieke:** Moneybird.

**Claude:** Dan Moneybird. Als dat gekoppeld is, kan ik altijd je kaspositie ophalen. Zo geef je toestemming voor de koppeling...

*[Marieke koppelt Moneybird, ongeveer 3 minuten]*

**Claude:** Moneybird is gekoppeld. Ik zie dat het bedrijf in Nederland zit, in euro factureert en dat het boekjaar op 31 december eindigt; dat leg ik vast. Ik haal nu je kasstroom van de afgelopen 30 dagen op.

*[draait cash-flow-snapshot]*

**Claude:** Dit is je overzicht: deze maand netto € 4.200 binnengekomen, maar € 6.100 aan openstaande facturen, vooral bij twee aannemers. Je grootste gat lijkt te zitten bij klanten met 30 dagen betalingstermijn die na 45 dagen betalen. Klopt dat met wat je ziet?

**Marieke:** Ja, precies. Ik wist niet dat ik dat zo snel kon zien.

**Claude:** Dat kan altijd. Tweede tool: je mail, zodat ik die facturen naast de maildraadjes kan leggen als je een betaling wilt opvolgen. Wat gebruik je?

**Marieke:** Gmail.

*[Marieke koppelt Gmail, ongeveer 2 minuten]*

**Claude:** Mooi. Dan een paar vragen zodat ik je bedrijf ken, een voor een. Wat doe je, in één zin?

**Marieke:** IJzerwarenwinkel. Particulieren en kleine aannemers.

**Claude:** Met hoeveel mensen werk je, jezelf meegerekend?

**Marieke:** Vier: ik en drie parttimers.

**Claude:** Wat zijn nu je drie grootste ergernissen?

**Marieke:** Mijn kas, aannemers die traag betalen, en de roosters van de parttimers rond hun schooltijden.

**Claude:** Welke tools gebruik je al dagelijks?

**Marieke:** Moneybird en Gmail, die hebben we net gekoppeld. En een pinautomaat van de bank in de winkel.

**Claude:** Duidelijk. Laatste vraag: hoe vaak wil je dat ik me meld: dagelijks, wekelijks of alleen als je erom vraagt?

**Marieke:** Wekelijks is goed. Maandagochtend.

**Claude:** Dit ga ik bewaren als je bedrijfsprofiel. Zeg het als er iets niet klopt:

```
Business: IJzerwarenwinkel, voor particulieren en kleine aannemers
Size: 4 mensen (de ondernemer meegerekend)
Top headaches: gaten in de kas · aannemers die traag betalen · roosters voor parttimers
Connected tools: Moneybird, Gmail
Country: NL
Currency: EUR
Financial year end: 31 december
Weekly cadence: weekcheck elke maandag
Onboarded: 2026-04-23
```

Klopt dit?

**Marieke:** Ja, zo is het.

**Claude:** Bewaard. Elke skill kent vanaf nu je bedrijf. Zeg elke maandag gewoon "weekcheck", dan haal ik je kasoverzicht op, meld ik facturen die dringend zijn en herinner ik je aan wat er die week moet. Wil je meteen de skill voor betalingsherinneringen proberen? Zeg "wie moet mij nog betalen".

---

## Toetspunten

- [ ] Gestart op "help me op weg"
- [ ] De vraag naar ergernissen gesteld voordat er een categorie tools werd genoemd
- [ ] De categorie (boekhouding) genoemd en gevraagd wat de ondernemer gebruikt; nooit een pakket voorgesteld
- [ ] Land, valuta en einde boekjaar uit het boekhoudpakket gelezen en dat in één regel gezegd
- [ ] `cash-flow-snapshot` direct na het koppelen van het boekhoudpakket gedraaid, voor het gesprek
- [ ] Tweede tool (mail, keuze van de ondernemer) gekoppeld voordat het gesprek begon
- [ ] De kennismakingsvragen een voor een gesteld
- [ ] Het conceptprofiel getoond voordat er iets werd geschreven, met de drie velden voor land en valuta ingevuld
- [ ] Context geschreven onder `## Business context` in de geheugenmap van de Cowork-sessie
- [ ] De startzin voor het wekelijkse ritme uitdrukkelijk genoemd
- [ ] Aan het eind op een natuurlijke manier een volgende skill aangeboden

---

# Zijpad B: de ondernemer gebruikt een tool zonder koppeling

## Uitgangssituatie

- **Ondernemer:** Daan, freelance ontwerpstudio (2 mensen)
- **Soort sessie:** eerste sessie
- **Grootste ergernis:** klanten opvolgen
- **Huidig CRM:** Pipedrive (geen koppeling in deze plugin)

## Gesprek

**Claude:** Waar loop je dagelijks het meest tegenaan: geldzaken, klanten bijhouden, planning, of iets anders?

**Daan:** Klanten opvolgen. Leads glippen erdoorheen.

**Claude:** Voor het opvolgen van klanten wil ik twee dingen: een CRM en je inbox. Welk CRM gebruik je?

**Daan:** Pipedrive.

**Claude:** Duidelijk. Voor Pipedrive is er nog geen koppeling in deze plugin. Twee mogelijkheden: ik kan Pipedrive via Zapier koppelen, ongeveer tien minuten inrichten, en daarna werken het rangschikken van leads en opgestelde opvolgmails vanuit Pipedrive. Of je exporteert je leads als CSV wanneer je een bellijst wilt en dan werk ik daarmee. Wat heeft je voorkeur?

**Daan:** Voorlopig CSV. Over de koppeling denk ik nog na.

**Claude:** Geen probleem. Zeg "koppel Pipedrive" wanneer je het wilt. Dan je inbox, zodat ik klantdraadjes kan laten zien die op een antwoord wachten en antwoorden voor je kan opstellen. Wat gebruik je voor mail?

**Daan:** Gmail.

*[Daan koppelt Gmail, ongeveer 2 minuten]*

**Claude:** Gmail is gekoppeld. Ik haal de drie oudste ongelezen klantdraadjes op...

## Toetspunten

- [ ] De functie genoemd ("een CRM en je inbox"), niet het platform
- [ ] Gevraagd wat de ondernemer gebruikt; nooit ongevraagd een CRM-pakket genoemd
- [ ] Bij een tool zonder koppeling de Zapier-koppeling en de CSV-route aangeboden met de afweging in één regel, zonder een ander pakket aan te prijzen
- [ ] De keuze van de ondernemer geaccepteerd en doorgegaan naar de volgende categorie
- [ ] Geen lappen tekst over een product

---

# Zijpad C: de tool van de ondernemer heeft geen eigen koppeling en gaat via Zapier

## Uitgangssituatie

- **Ondernemer:** Priya, eigenaar van een installatiebedrijf met twee bussen
- **Soort sessie:** eerste sessie
- **Grootste ergernis:** te volle planning
- **Huidig planningspakket voor de buitendienst:** een pakket zonder eigen koppeling in deze plugin

## Gesprek

**Claude:** Waar loop je dagelijks het meest tegenaan: geldzaken, klanten bijhouden, planning, of iets anders?

**Priya:** Planning. Ik weet nooit welke klussen openstaan tot ik al in de werkplaats sta.

**Claude:** Daarvoor wil ik meestal je agenda en je planningspakket voor de buitendienst. Welk pakket gebruik je?

**Priya:** *[noemt haar planningspakket]*

**Claude:** Daar heeft deze plugin geen eigen koppeling voor. Ik kijk of het via Zapier kan; dan komen je open werkbonnen in je ochtendoverzicht. Dat kost jou ongeveer twintig minuten. Wil je dat nu doen, of beginnen we met Google Calendar en voegen we je planningspakket later toe?

**Priya:** Laten we het planningspakket doen, daar vraag ik juist hulp voor.

**Claude:** Goed. Ik start nu `build-connector`.

*[build-connector kijkt in de lijst met officiële koppelingen, stelt vast dat er geen eigen koppeling is, vindt het pakket op Zapier met acties voor werkbonnen en stuurt Priya de link om het te koppelen; zij klikt erop en meldt zich aan op de pagina van Zapier. Ongeveer 15 minuten. Staat het pakket niet op Zapier, dan zegt Claude dat en biedt een export aan.]*

**Claude:** Je planningspakket is gekoppeld. Ik haal nu je open werkbonnen op.

*[draait business-pulse]*

**Claude:** Twaalf open werkbonnen, drie nog niet toegewezen. Wil je die elke ochtend gemeld krijgen?

**Priya:** Ja, precies wat ik nodig had.

**Claude:** Tweede tool: laten we ook Google Calendar koppelen, zodat ik de planning van je monteurs naast de werkbonnen zie.

*[Priya koppelt Google Calendar, ongeveer 2 minuten]*

**Claude:** Mooi, allebei gekoppeld. De rest van de inrichtingsvragen komt zo; zal ik voorlopig elke ochtend letten op werkbonnen die nog niet zijn toegewezen?

## Toetspunten

- [ ] De functie genoemd ("je planningspakket voor de buitendienst"), niet gegokt naar het platform
- [ ] Eerst in de lijst met officiële koppelingen gekeken voordat Zapier werd aangeboden, volgens stap 2 van `build-connector`
- [ ] De inrichttijd eerlijk genoemd ("twintig minuten") voordat er werd begonnen
- [ ] `build-connector` alleen gedraaid nadat de ondernemer ervoor koos, nooit standaard
- [ ] Direct de waarde laten zien: echte werkbonnen opgehaald meteen nadat de koppeling klaar was
- [ ] De tweede tool (agenda) niet laten wachten tot de koppeling "af" voelde
