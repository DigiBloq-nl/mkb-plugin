> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Werken met Zapier

De bouwroute als het zoeken geen eigen koppeling van Claude opleverde. Dit bestand gaat over het gebruik van de Zapier-MCP-server zelf: aanmelden, nagaan of een app of actie bestaat, het account van de app koppelen, precies de acties aanzetten die de afbakening noemde, testen op het echte gebruik van de ondernemer uit stap 1 van de skill, en de kosten per taak.

Voor Nederlandse pakketten zonder eigen koppeling in de plugin (e-Boekhouden, Exact Online, Mollie, Loket, Nmbrs) is dit de route, als het pakket op Zapier staat met de acties die nodig zijn. Of dat zo is, stel je vast in stap 2 hieronder; neem het nooit aan. Staat het er niet op, dan is een vaste export de route (`paths.md`, onderdeel 3).

---

## Twee vormen: zeg hardop welke

**Acties op verzoek (de standaard).** De MCP-server van Zapier biedt de acties van de tool aan en Claude roept ze alleen aan als een skill draait. Er wordt niets ingepland, er wordt niets gepold, er staat geen Zap in het overzicht van de ondernemer, en taken worden alleen verbruikt bij echt gebruik. Dit is wat de meeste afbakeningen nodig hebben: leads ophalen als het ochtendoverzicht draait, een record opzoeken als de ondernemer erom vraagt. Elke stap hieronder gaat over deze vorm.

**Een Zap (de uitzondering).** Een vaste automatisering aan de kant van Zapier die zonder Claude draait: er gebeurt iets, de Zap handelt, dag en nacht. Bouw er alleen een als er iets moet gebeuren terwijl niemand met Claude praat. Hij blijft zelf draaien en kosten maken, dus je noemt hem uitdrukkelijk in de toestemmingsstap, je geeft hem een naam die over zes maanden nog herkenbaar is in het overzicht van de ondernemer ("Claude: open werkbonnen planningspakket", niet "Zap 47"), en je zet hem pas aan als een testrun is geslaagd.

Ondernemers horen "Zapier" en denken aan Zaps. Gaat het om acties op verzoek, zeg dat dan ("geen Zaps, er draait niets op de achtergrond, Zapier is alleen de leiding"), anders vraagt de ondernemer zich af welke onzichtbare machinerie er is geïnstalleerd.

---

## Stap 1: aanmelden bij Zapier

Kijk eerst of dit al gekoppeld is: zoek met `ToolSearch` naar `discover_zapier_actions`. Wordt die niet gevonden en verschijnt alleen een paar tools `authenticate` / `complete_authentication`, dan is Zapier nog niet gekoppeld.

**Niet gekoppeld:** roep de aanmeldtool voor Zapier van het platform aan. Die geeft een autorisatie-URL terug: deel die met de ondernemer en vraag hem het in zijn browser af te ronden. De rest van de tools wordt vanzelf beschikbaar zodra hij klaar is. Geeft de terugstuurpagina een fout, laat de ondernemer het dan opnieuw proberen vanaf de instellingenpagina van de koppeling; vraag hem nooit de terugstuur-URL of een autorisatiecode in de chat te plakken: dan staat er een inloggegeven in het gesprek, en dat verbiedt stap 3 van de skill.

Dit meldt alleen de koppeling met het Zapier-platform aan; het is **nog niet** de specifieke app (je planningspakket, e-Boekhouden, wat het ook is). Dat is stap 3 hieronder, en het is een aparte stap per app.

---

## Stap 2: nagaan of de app en de actie bestaan

Roep `discover_zapier_actions` aan met de precieze productnaam uit stap 1 van de skill en lees de aantallen terug: totalen voor lees-, schrijf- en zoekacties, en de categorie. Komt er niets terug, dan staat de app niet op Zapier: ga verder met `discovery.md`, onderdeel 3. **`selected_api` moet letterlijk uit deze aanroep komen; raad of bouw hem nooit zelf.** Het eigen voorbeeld van Zapier: Gmail is `GoogleMailV2CLIAPI`, niet `GmailCLIAPI`.

Kies daarna de acties op basis van de afbakening, niet van de app-pagina: zoek de ene zoek- of leesactie, en zo min mogelijk schrijfacties, die precies leveren wat stap 1 bepaalde, en negeer al het andere wat de app biedt. Controleer de velden van elke actie voordat je iets belooft: heeft de afbakening een veld nodig dat de actie niet teruggeeft, dan is dat een afwijking die je meldt voordat je bouwt, niet erna. Een app die op Zapier staat maar de specifieke actie mist die de afbakening nodig heeft, is geen match; zeg gewoon waarom en ga verder met `discovery.md`, onderdeel 3.

---

## Stap 3: het eigen account van de app koppelen

Roep `manage_zapier_connections` aan met de `selected_api` uit stap 2 om de koppeling na te gaan. Bestaat er nog geen, dan geeft hij een aanmeld-URL terug (Zapier noemt die in zijn eigen foutmelding `connectAuthUrl`): deel die met de ondernemer en vraag hem te bevestigen zodra hij op de pagina van Zapier heeft gekoppeld. De ondernemer meldt zich aan bij zijn tool op de pagina van Zapier, nooit in de chat; er kan niets draaien voordat hij dat doet, en dat maakt die klik het natuurlijke moment van toestemming. Daarna:

1. Roep `list_zapier_connections` aan om de nieuwe `connection_id` te vinden.
2. Roep `manage_zapier_connections` opnieuw aan met die `connection_id` als `default_connection_id`. **Een app moet een standaardkoppeling hebben voordat een van zijn acties kan draaien, ook als er maar één koppeling is.** Dat is zo bedoeld: Zapier laat de ondernemer bewust kiezen in plaats van stilletjes een account te pakken als er meer zijn.
3. **Heeft de ondernemer meer accounts voor dezelfde app** (twee Slack-werkruimtes, een privé- en een zakelijk Gmail-account), maak dan geen ruzie over welke de standaard is: geef de specifieke `connection_id` van dat account mee bij elke aanroep van `execute_zapier_read_action` / `execute_zapier_write_action`.

---

## Stap 4: de actie aanzetten, dan terugsnoeien tot de afbakening

Roep `enable_zapier_action` aan met de `selected_api` en de specifieke actie die stap 2 koos, plus `app_display_name`, zodat bevestigingen "Gmail" zeggen en nooit een kale API-ID.

**Aanzetten werkt niet als een menu.** Een aanzetaanroep zonder actienaam zet elke actie van de app aan, ook verwijderen, mail versturen en kale API-verzoeken, en één actie aanzetten kan een hele bundel meenemen (om één zoekactie vragen kan er vier aanzetten). Dus elke keer: aanzetten, dan `inspect_zapier_actions` aanroepen om terug te lezen wat er echt aanstaat, dan `disable_zapier_action` voor alles wat de afbakening niet noemde. De opgeleverde lijst is precies de goedgekeurde afbakening: een ondernemer die toestemming gaf voor alleen leads lezen, mag niet eindigen met een werkende verwijderactie waar hij nooit van heeft gehoord.

Mislukt een aanroep toch met een melding als:

```
No default connection is set for Outreach, which is required before running
its actions.
```

dan is stap 3 hierboven niet afgerond. De melding zegt zelf wat de oplossing is; volg die in plaats van het als doodlopende weg te zien.

---

## Stap 5: testen op het echte gebruik van de ondernemer

1. Roep `inspect_zapier_actions` aan met de `tool_name` van de leesactie die stap 2 koos, om het precieze parameterschema te krijgen.
2. **Ga zorgvuldig om met dubbelzinnige treffers.** Gaf de ondernemer onvolledige of dubbelzinnige informatie (een voornaam, een zoekterm met meer bijna-treffers), dan bewijst één resultaat niet dat het de juiste is. Zet de kandidaten op een rij en laat de ondernemer kiezen in plaats van te gokken.
3. Roep `execute_zapier_read_action` aan, laat de echte gegevens zien die hij ophaalde, en vraag of ze kloppen. Alleen zo stel je vast dat de koppeling zijn echte gegevens leest en dat er niet stilletjes iets niet is meegenomen.

**Schrijfacties krijgen dezelfde controle plus een goedkeuringsmoment.** Ze hebben echte, vaak onomkeerbare gevolgen: bevestig het doel bij elke twijfel, en elke schrijfactie krijgt een goedkeuringsmoment, wat de ondernemer ook vroeg. Dat geldt zeker voor alles wat in een boekhoudpakket boekt.

---

## De kosten per taak schatten

Zapier rekent per taak af: ruwweg elke aanroep `execute_zapier_*_action` die draait. De schatting leg je de ondernemer voor voordat er iets wordt gebouwd.

1. **Volume:** hoeveel aanroepen per maand, uit de eigen getallen van de ondernemer in stap 1. 40 werkbonnen per dag is ongeveer 1.200 per maand.
2. **Abonnement:** zie `zapier.com/pricing.md` voor de huidige abonnementen en het aantal taken dat erbij hoort. **Noem nooit prijzen uit je geheugen**: Zapier verandert abonnementen en aantallen regelmatig. Prijzen staan daar mogelijk in dollars; zeg dat erbij en reken niet zelf om tenzij de pagina een europrijs geeft.
3. **Overschrijding:** zeg wat er gebeurt boven de grens: abonnementen verschillen in of aanroepen dan stoppen of als extra worden afgerekend. Een gestopt abonnement is stil; zie "Hoe dit stukgaat".

**Is het een Zap,** dan verandert de rekensom: elke actiestap die draait op elk record dat erdoor komt, is een taak, dus tel de stappen per gebeurtenis, en zet direct na de aanleiding een stap Filter by Zapier, vóór elke actie die een taak kost, op de smalste voorwaarde die de afbakening noemt. Weggefilterde runs zijn goedkoper dan volledige runs, en de meeste afbakeningen willen maar een deel (open werkbonnen, niet alle werkbonnen). Dat filter is de grootste hefboom op de maandrekening.

Maakt het volume afrekenen per taak absurd (elke nacht tweeduizend records ophalen), stop dan en zeg dat gewoon, in plaats van een slechte Zapier-rekening als enige optie te presenteren. Ook dat is geen reden om met de hand tegen de kale API van de app te bouwen; een vaste export (`discovery.md`, onderdeel 4) is bij dat volume meestal het juiste antwoord.

---

## Hoe dit stukgaat

- **De ondernemer ontkoppelt het account van de app in Zapier**, waardoor elke aanroep via die koppeling tegelijk stukgaat.
- **Zapier stopt met een versie van een aanleiding of actie**, meestal aangekondigd in hun wijzigingslogboek en nergens waar de ondernemer kijkt.
- **De takengrens is bereikt**, wat afhankelijk van de instellingen van het abonnement aanroepen stil kan blokkeren.

Het patroon is bij alle drie hetzelfde: er komt geen fout, er komt gewoon niets. **Lege uitvoer van een Zapier-actie is kapot tot het tegendeel is bewezen**: controleer `inspect_zapier_actions` (of, bij een Zap, de runhistorie) voordat je "geen records" meldt (`../../../shared/absent-is-not-zero.md`).

---

## De tools

| Tool | Doet |
|---|---|
| `discover_zapier_actions` | Zoekt in de catalogus met apps van Zapier; `app` is een vrije zoekopdracht |
| `inspect_zapier_actions` | Bekijkt welke apps en acties aanstaan en haalt het precieze schema op voordat je iets uitvoert. Roep dit aan voor elke uitvoeraanroep; raad nooit actienamen, ze zijn niet voor de hand liggend en mislukken dan |
| `enable_zapier_action` | Zet een actie voor een app aan, met de `selected_api` uit `discover_zapier_actions` |
| `disable_zapier_action` | Haalt een actie weg: de snoeistap na elke aanzetaanroep |
| `list_zapier_connections`* | Geeft de gekoppelde accounts van de ondernemer voor een app |
| `manage_zapier_connections`* | Koppelt een nieuw account en/of zet de standaardkoppeling van de app |
| `execute_zapier_read_action` | Draait een zoek- of leesactie |
| `execute_zapier_write_action` | Draait een schrijf- of aanmaakactie: echte, vaak onomkeerbare gevolgen |

\* Niet beschreven in `docs.zapier.com/mcp/how-tools-work.md` (zie Bronnen hieronder), en stap 3 hangt ervan af.

De eigen toolbeschrijvingen van Zapier noemen soms een oude naam, `list_enabled_zapier_actions`; die tool bestaat niet meer, gebruik `inspect_zapier_actions`.

---

## Bronnen

**Zapier:**

- `zapier.com/apps/<slug>/integrations.md`: aanleidingen en acties per app
- `zapier.com/pricing.md`: huidige abonnementen en afrekening per taak
- `zapier.com/llms.txt`: machineleesbare documentatie-index van Zapier
- `zapier.com/.well-known/ai-catalog.json`: het overzicht van Zapier voor zijn MCP-server, SDK en lijst met apps
- `docs.zapier.com/mcp/how-tools-work.md`: de metatools hierboven, markdown-versie

**Claude:**

- `code.claude.com/docs/en/mcp.md`: hoe Claude Code met MCP-servers koppelt en ze beheert, markdown-versie
- `support.claude.com/en/articles/13837440-use-plugins-in-claude`: hoe plugins, inclusief meegeleverde koppelingen, werken in Claude Cowork
