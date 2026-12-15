> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Zoeken

Dit bestand beschrijft hoe je, in een vaste volgorde, zoekt naar manieren om met de genoemde tool te koppelen. Zodra een onderdeel een match oplevert, stop je; de andere routes hoef je dan niet meer af. Meestal bestaat er al iets, en dat vinden kost tien minuten tegenover een uur bouwen.

---

## 1. Zoek in de eigen koppelingen van Claude

**Eerst: `ToolSearch`.** Kijk of Claude deze tool al kan bereiken:

1. Roep `ToolSearch` aan met de precieze productnaam als zoekopdracht, bijvoorbeeld `ToolSearch({query: "e-Boekhouden", max_results: 5})`.
2. Levert dat niets bruikbaars op, probeer het dan één keer opnieuw met de categorie in plaats van de merknaam (bijvoorbeeld `"accounting"` of `"field service management"`).

`ToolSearch` vindt alleen koppelingen die al voor deze sessie zijn ingesteld: geen treffer betekent niet dat er geen server bestaat die alleen nog niet is toegevoegd. Een treffer kan twee keer terugkomen, als eigen ingang van de ondernemer en als registratie van de plugin `mkb:<naam>`; dat is één koppeling: gebruik de ingang die geautoriseerd is, die van de ondernemer als ze het allebei zijn (`../../../shared/connector-neutrality.md`, "Eén koppeling, twee registraties").

Koppelingen die de plugin al meelevert, staan in `plugins/mkb/.mcp.json` (onder meer Digibloq, Moneybird, Xero en Zoho Books voor de boekhouding). Noemt de ondernemer een van die pakketten, dan is koppelen via de plugin het antwoord. e-Boekhouden en Exact Online staan er niet in; zoek voor die pakketten gewoon verder volgens dit bestand.

**Daarna: zoek in het MCP-register.** Levert `ToolSearch` niets op, kijk dan of er ergens in het open ecosysteem een MCP-server voor deze tool bestaat:

1. Zoek met `ToolSearch` naar een tool `SearchMcpRegistry`; sommige omgevingen bieden die zelf aan. Is hij er, roep hem dan aan met de productnaam.
2. Anders: roep `WebFetch` aan op `https://registry.modelcontextprotocol.io/v0.1/servers?search=<precieze productnaam>`, een openbare API zonder aanmelding met dezelfde onderliggende gegevens.

Een server uit het register is niet door de makers van deze plugin gecontroleerd. Noem wie hem aanbiedt, zeg dat het geen officiële koppeling van de leverancier is als dat zo is, en laat de ondernemer beslissen voordat hij er gegevens aan geeft.

Levert een van de stappen hierboven een match op, dan is dit het antwoord: de ondernemer door het koppelen begeleiden is het hele werk, en de beste uitkomst. Anders ga je door naar onderdeel 2.

---

## 2. Zoek in de koppelingen van Zapier

**Hoofdroute: de Zapier-MCP is er.** Deze plugin noemt hem in `.mcp.json`, dus dat is normaal gesproken zo:

1. Zoek met `ToolSearch` naar `discover_zapier_actions`, het eigen zoekgereedschap van Zapier voor apps en acties, en draai het met de precieze productnaam uit stap 1.
2. Staat de app erin, kijk dan of de specifieke aanleiding (trigger) of actie die dit gebruik nodig heeft erbij zit, niet alleen of de app zelf op Zapier staat. Een app die op Zapier staat maar de ene actie mist die de afbakening nodig heeft, is geen match: zeg dat gewoon en ga door naar onderdeel 3.

**Terugval: de Zapier-MCP is niet geïnstalleerd of niet bereikbaar.** Kijk dan direct in de openbare lijst met apps:

1. Haal met WebFetch `zapier.com/apps/<product-slug>/integrations.md` op (de markdown-versie, niet de HTML-pagina) om te zien of de app erin staat en waarmee hij koppelt.
2. Zie dit als minder zeker dan de MCP-route: het bevestigt dat de app op Zapier staat, maar niet welke aanleiding of actie beschikbaar is. Bevestig dat zodra de MCP-koppeling er is.
3. Is nog onduidelijk welke ingang je moet gebruiken, dan zijn `zapier.com/llms.txt` en `zapier.com/.well-known/ai-catalog.json` de eigen machineleesbare overzichten van Zapier van zijn zoekingangen (MCP, SDK, lijst met apps): een kaart van waar je moet kijken, geen zoekgereedschap op zich.

**Past het, en wat kost het.** Zapier past goed als de behoefte een opzoeking of een actie op verzoek is, als het volume laag is, of als het alternatief een kwetsbare eigen bouw is. Het past slecht bij grote hoeveelheden historische gegevens, of overal waar kosten per taak oplopen: Zapier rekent per taak af. Kijk op `zapier.com/pricing.md` naar de abonnementen en hoe taken worden afgerekend voordat je deze route kiest; de schatting leg je de ondernemer voor (`use-zapier.md`, "De kosten per taak schatten").

Is er geen koppeling voor deze app of dienst gevonden, ga dan door naar onderdeel 3.

---

## 3. Zoek naar een gedocumenteerde API

De meeste moderne SaaS heeft een API, ook als de prijzenpagina het niet noemt. Dit is achtergrond over wat technisch kan, nooit een route om met de hand tegenaan te bouwen, volgens de eigen regel van de skill.

1. Haal met WebFetch `docs.<leverancier>.com` of `developer.<leverancier>.com` op (of de `.nl`-variant); de meeste leveranciers publiceren API-documentatie op een van die adressen.
2. Werkt geen van beide, zoek dan in de kennisbank van de leverancier naar "API", en kijk in de accountinstellingen van de ondernemer naar een onderdeel voor API-sleutels. Zo'n onderdeel bewijst dat er een API is, ook als die niet is gedocumenteerd.
3. Nog steeds niets, kijk dan op het communityforum van de leverancier naar vragen over koppelingen; daar komt het bestaan van een API vaak boven voordat het officieel is gedocumenteerd.

Wat je vaststelt als je iets vindt (aanmelding, gegevensstromen en limieten; sla SDK-documentatie, handleidingen en marketingpagina's over):

| Vraag | Waarom het ertoe doet |
|---|---|
| Manier van aanmelden | OAuth en tokens zijn prima. Alleen een wachtwoord is een probleem om te melden. |
| Limieten op aanroepen | Bepaalt of een dagelijkse ophaalronde haalbaar is |
| De specifieke gegevensstromen die nodig zijn | Niet de hele API, alleen wat stap 1 afbakende |
| Of het abonnement van de ondernemer API-toegang bevat | Zit vaak alleen in duurdere abonnementen; controleer dat voordat je iets bouwt |
| Of schrijven wordt ondersteund | Bepaalt wat mogelijk is, en welke goedkeuringsmomenten nodig zijn |
| Het wijzigingslogboek | Hoe vaak de API breekt: achtergrond over hoe betrouwbaar de tool is, ook al wordt er niets tegenaan gebouwd |

**Controleer het abonnement vroeg.** Bouwen tegen een API die niet in het abonnement van de ondernemer zit, is een verloren middag, en dat gebeurt vaak.

**Gedocumenteerde API of niet, het zoeken stopt hier nooit: het is achtergrond voor wat je straks zegt, nooit een bouwroute.** Ga door naar onderdeel 4.

---

## 4. Kijk naar een vaste export

Onderschat, en vaak het beste antwoord.

Veel systemen kunnen op vaste momenten een rapport mailen of een CSV klaarzetten: dagelijks, wekelijks, maandelijks. Is de behoefte "elke ochtend de werkbonnen ophalen", dan doet een vaste export naar een inbox die in de gaten wordt gehouden het met bijna niets wat kan stukgaan, en zonder iets te koppelen aan de kant van Claude: de ondernemer stelt het in zijn eigen instellingen in.

Waar je kijkt: rapportinstellingen, geplande rapporten, abonnementen, automatische verzending, exportfuncties. Bij boekhoudpakketten zijn het vaak exports van openstaande posten, grootboekmutaties, relaties of btw-overzichten.

**Dit is geen mindere optie.** Er zijn geen tokens die verlopen, geen limieten, geen API-wijzigingen bij de leverancier en geen rekening per taak. Voor een dagelijkse behoefte is het vaak gewoon beter dan een live koppeling. De zwakte is vertraging en dat het stil faalt; het inrichten en de controle op verouderde gegevens staan in `paths.md`, onderdeel 3.

---

## 5. Echt niets

Zeldzamer dan het lijkt, maar het komt voor: sommige oudere, lokaal geïnstalleerde en branchespecifieke systemen hebben helemaal geen ingang van buiten.

Zeg het eerlijk, en geef de opties die overblijven:

```
Eerlijk antwoord: je lokaal geïnstalleerde pakket heeft geen API en staat niet
op Zapier. Hier is niets nets mogelijk.

Twee dingen die wel werken:
  - Je kunt met de hand naar CSV exporteren. Zet je dat bestand elke week
    klaar, dan werkt alles daarna ermee.
  - Er is een functie voor geplande rapporten die een pdf mailt. Lastiger in
    te lezen, maar automatisch.

De CSV is betrouwbaarder. Zullen we dat proberen?
```

Een eerlijk nee met een omweg is nuttiger dan een kwetsbare bouw op schermniveau die de ondernemer niet kan onderhouden.

---

## De uitkomst melden

Zeg voordat je iets bouwt wat je vond en wat het in tijd betekent:

```
Je planningspakket staat niet in de lijst met koppelingen van Claude, maar wel
op Zapier, met zoekacties voor werkbonnen die dekken wat je nodig hebt.

Eén ding: bij jouw volume kom je bij Zapier op een betaald abonnement uit. Goed
om te weten voordat we bouwen.

Het inrichten kost jou ongeveer twintig minuten. Zal ik je erdoorheen helpen?
```

Of, voor een Nederlands boekhoudpakket:

```
e-Boekhouden heeft geen eigen koppeling in deze plugin. [Wat stap 2 opleverde:
staat het op Zapier, met welke acties, of niet.] Wat altijd kan: elke maandag
een export van je openstaande posten in een vaste map. Dan werken
invoice-chase en cash-flow-snapshot daarmee.
```

Onthoud de regel van de skill: ook als het zoeken een nette, gedocumenteerde API oplevert, is dat achtergrond, geen bouwroute. De bouwroute is Zapier, of een vaste export als Zapier de tool niet heeft.

Kosten, moeite en blokkade in drie regels. Dat is genoeg voor de ondernemer om te beslissen.
