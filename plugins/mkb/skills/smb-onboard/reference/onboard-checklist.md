> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Startchecklist

## De zeven kennismakingsvragen

Een voor een. Wacht het volledige antwoord af voordat je doorgaat. Eén vervolgvraag mag als een antwoord vaag is; vraag niet verder door.

1. **Branche en soort bedrijf.** "Wat voor bedrijf heb je? Zeg het in één zin."
2. **Omvang van het team.** "Met hoeveel mensen werk je, jezelf meegerekend?"
3. **De drie grootste ergernissen.** "Wat zijn nu je drie grootste ergernissen: de dingen die je tijd opslokken of waar je van wakker ligt?"
4. **Tools die je al gebruikt.** "Welke tools gebruik je al dagelijks? Je boekhoudpakket, mail, webwinkel of kassa, een CRM, chat met je team..." Vraag per categorie, nooit naar een productnaam. De ondernemer noemt de pakketten.
5. **Gewenst ritme.** "Hoe wil je dat ik me meld: dagelijks, wekelijks of alleen als je erom vraagt?"
6. **Website en huisstijl.** Draai de vastleg- en voorbeeldroute van de skill `brand-style` (stap 2 en 3 daar): een geplakte websitelink haalt logo, kleuren en slogan vanzelf op; zonder site wordt een omschrijving in gewone woorden ("bosgroen en crème") vertaald naar kleuren. Nooit hexcodes, kleurkiezers of uploads. De welkomstpagina in stap 6 is meteen het live voorbeeld.
7. **Uitvoervorm.** Draai stap 4 van `brand-style`: de meerkeuzevraag uit zes: visuele pagina's (standaard), Word-documenten, markdown, Notion-pagina's, Canva-documenten of wat het beste past per skill. Bewaar het antwoord letterlijk als een van: `visual artifacts`, `docx`, `md`, `notion`, `canva`, `best for skill`.

Heeft de ondernemer weinig tijd, beperk het dan tot vraag 1, 3 en 4: die drie voeden de meeste andere skills. Overgeslagen vragen houden hun standaardwaarde (visuele pagina's voor de uitvoer).

---

## Volgorde van koppelingen

Koppel de ergernis die de ondernemer noemt aan de twee **categorieën** tools die hij eerst koppelt. De plugin raadt binnen een categorie nooit een pakket aan (`../../../shared/connector-neutrality.md`): hij vraagt wat de ondernemer al gebruikt en koppelt dat.

| Grootste ergernis | Eerste categorie | Tweede categorie | Recept om de waarde te laten zien |
|---|---|---|---|
| Geld en facturen | Boekhoudpakket | Betalingen of kassa | `cash-flow-snapshot` |
| Klanten opvolgen | CRM | Mail | `lead-triage`: de snelle groeiwinst, zet op volgorde wie je eerst terugbelt |
| Personeel werven, vacatures | Mail | Agenda | `job-post-builder` |
| Overzicht houden | Bureaublad (mappen inrichten) | Mail | Demonstratie van een mappenstructuur op het bureaublad |
| Te volle agenda | Agenda | Mail | `business-pulse` |
| Online verkopen, voorraad | Webwinkel of kassa (met bestellingen en voorraad) | Boekhoudpakket | `inventory-planner` |
| Algemeen of weet het niet | Mail | Boekhoudpakket | `cash-flow-snapshot` |

Eén optionele derde categorie bij de rij klanten opvolgen: **leaddata en verrijking**, die bedrijfsgrootte en branche aanvult als de leads in het CRM geen bedrijfsgegevens hebben. Daar betaal je per regel (credits), dus het is nooit de eerste vraag en hier wordt geen pakket genoemd. Heeft de ondernemer er al een, koppel die dan na het CRM en `lead-triage` gebruikt hem; zo niet, dan draait het recept zonder.

**Hoe je een categorie vult.** Vraag wat de ondernemer ervoor gebruikt: *"Welk boekhoudpakket gebruik je?"* Daarna een van deze drie, in deze volgorde, één keer gezegd met de afweging in één regel:

1. **De plugin heeft de koppeling** (zie de tabel met categorieën in `../../../shared/connector-neutrality.md`; voor de boekhouding zijn dat Digibloq, Moneybird, Xero en Zoho Books): begeleid het koppelen.
2. **De plugin heeft hem niet** (bijvoorbeeld e-Boekhouden, Exact Online, Mollie, Loket of Nmbrs): bied `build-connector` aan, die eerst in de lijst met officiële koppelingen kijkt en anders via Zapier koppelt. Zeg wat de koppeling oplevert en hoeveel inrichttijd het kost.
3. **De ondernemer wil de Zapier-route niet, of heeft geen tool in die categorie**: draai de route zonder koppeling van het recept (CSV-export, geplakte tekst) en ga naar de volgende categorie. Noem de categorie, niet een product, als je zegt wat het overzicht vollediger zou maken.

Stel nooit voor dat de ondernemer overstapt op een pakket dat de plugin ondersteunt. Vraagt hij "welke moet ik nemen?", dan is dat een uitdrukkelijke uitnodiging: beschrijf wat elke koppeling in de categorie oplevert, in evenveel woorden per pakket, alfabetisch, en laat de keuze bij hem.

---

## Keuze van het recept

Draai het recept direct nadat de **eerste** koppeling werkt; wacht niet op de tweede. Zijn er bij de start van de sessie al koppelingen actief, draai dan het passende recept voor de grootste ergernis voordat je aan de vragen begint. Per categorie, welke koppeling die ook vult:

1. Elk boekhoudpakket, of elke koppeling voor betalingen of kassa: `cash-flow-snapshot`
2. Elk CRM: `lead-triage` (zet de open leads op volgorde en raad de terugbelacties van vandaag aan; er wordt niets teruggeschreven)
3. Elke webwinkel- of kassakoppeling met bestellingen en voorraad: `inventory-planner` (een koppeling die alleen betalingen en geen voorraad heeft, hoort bij stap 1)
4. Elke mailkoppeling: zoek naar ongelezen mails over facturen en laat de belangrijkste 3 zien
5. Agenda: `business-pulse`
6. Alleen het bureaublad: loop de mappenstructuur door en maak de aanbevolen indeling

### Technische stappen per koppeling

Dit zijn technische stappen die één koppeling nodig heeft voordat zijn recept kan draaien. Het zijn geen voorkeuren.

- **HubSpot, is het portaal klaar:** tel voordat je `lead-triage` als recept draait de contacten met één aanroep `search_crm_objects` (limit 1; lees `total`). Nul betekent dat het recept een lege lijst zou rangschikken: zeg dat in één regel, bied `manage_onboarding` aan (action `SET_GOAL`) om de eigen inrichting van HubSpot te starten, en draai het recept pas als er contacten zijn, of op een geplakte leadlijst als de ondernemer dat liever heeft. `get_user_details` geeft ook een vlag `onboarded`; zie die als hint over de begeleide inrichting van HubSpot, niet als de toets, want een portaal met honderden contacten kan nog steeds `onboarded: false` geven. Dit is een technische stap voor één koppeling, geen voorkeur.
- **Moneybird en Digibloq:** voor deze koppelingen zijn nog geen technische stappen vóór het eerste recept vastgesteld. Werkt de ondernemer met meer dan één administratie, kies dan de administratie volgens `../../../shared/tenant-scope.md` en vraag het als het niet eenduidig is.

### Land, valuta en boekjaar: eerst uit het boekhoudpakket, dan uit de webwinkel

Werkt de eerste boekhoudkoppeling, lees dan de gegevens van de administratie voordat het recept draait en vul de drie velden voor land en valuta in het profiel in zonder het te vragen: Xero `get_organisation_info` en `get_organisation_financial_year`; Zoho Books `get_organization` (`country_code`, `currency_code` en `fiscal_year_start_month`, een maandindex vanaf nul: het boekjaar eindigt op de laatste dag van de maand vóór die index). Voor Digibloq en Moneybird: gebruik wat de toollijst van de gekoppelde server biedt; veldnamen verschillen per pakket (`../../../shared/currency-and-locale.md`). Neem wat de koppeling geeft.

Is er geen boekhoudpakket gekoppeld maar wel een webwinkel, lees dan de winkelgegevens: Shopify `get-shop-info` (land en valuta). Een webwinkel kent geen einde boekjaar, dus vraag alleen dat ene veld tijdens het gesprek: *"Wanneer eindigt je boekjaar?"* Vraag niet opnieuw naar land of valuta. Webwinkels zijn hier gelijkwaardig, net als overal (`../../../shared/connector-neutrality.md`): lees wat gekoppeld is.

Is er geen boekhoudpakket en geen webwinkel gekoppeld, of mist er een veld, stel dan tijdens het gesprek één vraag: *"In welk land zit je bedrijf, en in welke valuta factureer je?"* Het einde van het boekjaar krijgt pas de gangbare waarde van het land (in Nederland meestal 31 december) nadat de ondernemer die bevestigt. De regel en de opmaak van de velden staan in `../../../shared/currency-and-locale.md`.

---

## Profiel van de ondernemer: opmaak om te bewaren

Schrijf dit blok naar de geheugenmap van de Cowork-sessie onder de kop `## Business context`. Elke andere skill zoekt dit onderdeel op de kop. Verander de kop en de veldnamen niet: ze blijven Engels, omdat alle skills en gedeelde bestanden ze zo lezen. De waarden schrijf je in het Nederlands.

```markdown
## Business context

- **Business:** <één zin: branche, product of dienst>
- **Size:** <aantal mensen, de ondernemer meegerekend>
- **Top headaches:** <ergernis 1> · <ergernis 2> · <ergernis 3>
- **Connected tools:** <lijst met actieve koppelingen, gescheiden door komma's, op productnaam: "Trello", nooit een registratienaam als "mkb:trello">
- **Country:** <ISO 3166 tweeletterige code, bijvoorbeeld NL, BE, DE>
- **Currency:** <ISO 4217 code waarin het bedrijf factureert, meestal EUR>
- **Financial year end:** <dag en maand, meestal 31 december>
- **Weekly cadence:** <startzin en dag, bijvoorbeeld "weekcheck elke maandag">
- **Website:** <URL, als die er is>
- **Brand colors:** <hoofd- en tweede kleur, van de website of uit de omschrijving van de ondernemer, als die er is>
- **Logo:** <URL van het logo, van de website gehaald, als dat er is>
- **Output preference:** <"visual artifacts" (standaard), "docx", "md", "notion", "canva" of "best for skill">
- **Notion destination:** <de bovenliggende pagina of database die de ondernemer opgaf voor uitvoer van skills, als de voorkeur "notion" is; één keer gevraagd, de eerste keer dat een skill het nodig heeft>
- **Canva brand kit:** <naam en id van de Canva brand kit die de ondernemer koos voor uitvoer van skills, of "none", als de voorkeur "canva" is; één keer gevraagd, door stap 4 van brand-style of de eerste keer dat een skill het nodig heeft>
- **Onboarded:** <JJJJ-MM-DD>
```

Bestaat er al een geheugenbestand, voeg dan alleen het onderdeel `## Business context` toe of werk het bij. Raak de rest niet aan.

KvK-nummer, btw-identificatienummer en adres horen niet in dit blok tenzij de ondernemer ze zelf geeft; verzin ze nooit (`../../../shared/nl-fiscaal-kader.md`).

**Terugkerende sessies met een ouder profiel.** Staat het blok er maar zonder regel Country, Currency of Financial year end (profielen van voordat deze velden bestonden), lees ze dan uit het boekhoudpakket als dat gekoppeld is, stel anders de ene vraag over land en valuta, en werk alleen die drie velden bij. Geen nieuw kennismakingsgesprek.
