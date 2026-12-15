---
name: tax-prep
description: >
  Bereidt de btw-aangifte per tijdvak (meestal per kwartaal) voor als keten:
  eerst bevestigt month-end-prep dat de boeken zijn afgesloten en aangesloten,
  daarna komt uit die cijfers het btw-overzicht per rubriek, de opgaaf ICP,
  de controle op de KOR, een lijst twijfelachtige boekingen en een pakket voor
  de accountant. Rond de jaarwisseling volgt tax-season-organizer voor de
  jaarafsluiting en de IB- of VPB-voorbereiding. Vereist een boekhoudpakket
  (Digibloq, Moneybird, Xero of Zoho Books, of e-Boekhouden en Exact Online via
  build-connector of export). Voorbereiding, nooit fiscaal advies, er wordt
  niets ingediend. Gebruik dit bij "maak de btw-aangifte klaar", "hoeveel btw
  moet ik betalen", "opgaaf ICP", "doe ik mee aan de KOR", "zet alles klaar
  voor de accountant", "het kwartaal is om", "jaarafsluiting" of een naderende
  aangiftetermijn. Zijn de boeken over het jaar al dicht, ga dan voor de
  jaarafsluiting direct naar tax-season-organizer.
allowed-tools: Read, WebFetch
---

> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

Draai de belastingketen. Eerst de boeken, dan de aangiftestukken. Die volgorde is niet optioneel: een btw-overzicht uit boeken die niet zijn aangesloten, is een bedrag dat de ondernemer bij de Belastingdienst aangeeft.

Argumenten lezen:
- `--mode` (standaard afgeleid van de datum: januari tot en met maart is `beide`, anders `btw`): `btw`, `jaar` of `beide`
- `--periode` (standaard het laatst afgelopen aangiftetijdvak, bijvoorbeeld `2026-K3`; bij `jaar` het afgelopen boekjaar)

**Kader:** open elk stuk met "Voorbereid ter controle door de ondernemer of de accountant. Dit is geen fiscaal advies." Bedragen, tarieven, grenzen en termijnen haal je uit de administratie, uit `../../shared/nl-fiscaal-kader.md` of uit een brief van de Belastingdienst; noem er geen die daar niet staan, en neem een markering `[te controleren]` uit het kader over in de uitvoer.

**Een boekhoudpakket is nodig:** Digibloq, Moneybird, Xero of Zoho Books, welke er gekoppeld is (`../../shared/connector-neutrality.md`), of e-Boekhouden en Exact Online via `build-connector` of een export. Zonder koppeling vraag je vóór de start om een export van de grootboekmutaties over de periode (in elk geval de omzet- en btw-rekeningen) en een lijst van verkoopfacturen met btw-bedrag, tarief en btw-nummer van de afnemer.

**Controleer het land vóór stap 1.** Lees `Country` uit het blok `## Business context` (`../../shared/currency-and-locale.md`). Het btw-overzicht in stap 2 is gebouwd voor de Nederlandse aangifte. Zit het bedrijf niet in Nederland, zeg dat in één regel, draai stap 1 zodat de boeken zijn afgesloten, en geef de ondernemer het afgesloten pakket voor zijn boekhouder in plaats van een Nederlands btw-overzicht. Draai de Nederlandse indeling niet.

## Stap 0: Bevestig de modus en het tijdvak

Is `--mode` niet meegegeven, zeg dan in één regel welke modus je afleidt en laat de ondernemer bijsturen: "Het is eind januari, dus ik zet de btw-aangifte over het vierde kwartaal klaar en begin daarna aan de jaarafsluiting voor de accountant. Wil je iets anders?" Houd geen intakegesprek: de ondernemer typte /tax-prep.

**Lees het aangiftetijdvak uit het boekhoudpakket of de bedrijfscontext.** Meestal is het een kwartaal, maar per maand of per jaar komt ook voor, zoals de Belastingdienst het heeft vastgesteld. Staat het nergens, vraag het één keer en leg het vast. Neem nooit aan dat het een kwartaal is.

**Controleer de KOR.** Staat in de bedrijfscontext of het pakket dat de ondernemer meedoet aan de kleineondernemersregeling, dan doet hij in de regel geen btw-aangifte; of dat voor zijn situatie helemaal geldt (bijvoorbeeld bij zaken met het buitenland of verlegde btw) is `[te controleren]`. Zeg dat, en laat in plaats van het overzicht de omzet van het kalenderjaar tot nu toe zien tegenover de omzetgrens uit `../../shared/nl-fiscaal-kader.md`, met de markering `[te controleren]`. Is het onbekend, vraag het; neem het nooit aan.

## Stap 1: Eerst de boeken (month-end-prep)

Draai `month-end-prep` over de maanden waarop het belastingwerk steunt: de maanden van het aangiftetijdvak voor `btw`, het hele boekjaar voor `jaar`.

**Controleer voordat je opnieuw afsluit.** Kijk of elke maand al is afgesloten: aangesloten, geen open meldingen, pakket gemaakt.

- **Al afgesloten:** alleen controleren. Bevestig dat de aansluiting nog klopt en dat er na de afsluiting niets is geboekt, en zeg het in één regel: "Juli tot en met september zijn al afgesloten en sluiten nog steeds aan. Door naar het btw-overzicht." Draai de volledige afsluiting niet opnieuw voor een maand die de ondernemer vorige week afrondde.
- **Niet afgesloten:** draai de afsluiting voor de open maanden. Het goedkeuringsmoment van `month-end-prep` (stap 6) blijft gelden.
- **Deels afgesloten:** sluit alleen de open maanden af en controleer de rest.

**Erin:** de maanden in de periode. **Eruit:** aangesloten omzet en kosten, aangesloten bank, en een lijst van alles wat nog open staat.

### Het goedkeuringsmoment vóór stap 2

Zet niets klaar voordat de boeken in de periode rond zijn. Staan er nog posten open, zeg dan welke en wat ze met de btw doen:

> "Er staan nog elf bankmutaties zonder boeking, samen € 6.800. Zolang die niet zijn geboekt, mist het btw-overzicht mogelijk omzet of voorbelasting. Boek ze, of zeg dat ik door moet gaan; dan zet ik het als aanname in het overzicht."

Gaat de ondernemer toch door, dan wordt dat een genoemde aanname in het stuk, geen voetnoot.

## Stap 2: Het btw-overzicht klaarzetten

Gebruik alleen de aangesloten cijfers uit stap 1. Geeft het boekhoudpakket zelf een btw-overzicht of een aangifteconcept, neem dat als uitgangspunt en tel het na uit de onderliggende boekingen (`../../shared/boekhoudpakket-valkuilen.md`): een samenvatting is pas te vertrouwen als de regels hetzelfde zeggen.

**Wat je doet** (`reference/btw-aangifte.md` heeft de indeling en de controles):

1. **Omzet en btw per rubriek van de aangifte**, uit de boekingen: binnenlandse omzet per tarief (21%, 9%, overige tarieven), 0% of niet bij jou belast, verlegde btw, leveringen en diensten binnen en buiten de EU, en de voorbelasting. De indeling naar rubriek staat in het referentiebestand en is gemarkeerd `[te controleren]` tegen het actuele aangifteformulier.
2. **Aansluiting:** het saldo van de btw-rekeningen in het grootboek over de periode tegenover het totaal van het overzicht. Een verschil wordt genoemd met bedrag, niet weggepoetst.
3. **Twijfelachtige boekingen**, elk met datum, relatie en bedrag:
   - een inkoopfactuur met voorbelasting maar zonder factuur als bijlage (aftrek vraagt een factuur)
   - een verkoopfactuur zonder tarief of met een tarief dat afwijkt van eerdere facturen voor hetzelfde artikel
   - een buitenlandse zakelijke klant zonder btw-identificatienummer, of een factuur met "btw verlegd" zonder dat nummer
   - een binnenlandse factuur met "btw verlegd" buiten de bekende gevallen (bijvoorbeeld onderaanneming in de bouw)
   - een creditnota die niet bij een oorspronkelijke factuur hoort
   - boekingen in de periode met een datum na de vorige aangifte, die in een eerder tijdvak horen (mogelijk een correctie, laat dat beoordelen)
4. **Opgaaf ICP**, als er leveringen of diensten aan ondernemers in andere EU-landen zijn: per afnemer het btw-identificatienummer, het land en de bedragen, leveringen en diensten apart. Controleer dat elk nummer op de factuur staat; laat de geldigheid nagaan via de EU-controle op btw-nummers (VIES). Het tijdvak van de opgaaf ICP kan afwijken van dat van de aangifte `[te controleren]`.
5. **Termijn:** de uiterste datum voor aangifte en betaling volgens `../../shared/nl-fiscaal-kader.md`, met de markering `[te controleren]`.

**Bereken geen te betalen of terug te vragen eindbedrag als vaststaand.** Je telt op wat er geboekt is en laat zien waar iets ontbreekt. Het saldo dat uit het overzicht volgt, heet "volgens de administratie, nog te controleren".

**Gate:** geen voor het maken van het overzicht. **Er wordt nooit iets ingediend.** De aangifte doet de ondernemer in Mijn Belastingdienst Zakelijk of zijn boekhoudpakket, of de accountant.

Zeg waar de cijfers vandaan komen: "Dit overzicht is gemaakt uit afgesloten boeken tot en met 30 september, niet uit de losse bankmutaties." Die zin is waarom deze keten de moeite waard is.

Voorbeeld, Installatiebedrijf Van Dijk (fictief): "Btw derde kwartaal 2026: volgens de administratie € 14.320 verschuldigd over omzet en € 5.180 voorbelasting. Twee inkoopfacturen zonder bijlage (samen € 310 btw) en één Duitse klant zonder btw-nummer op de factuur. Uiterste datum: zie het kader, te controleren."

## Stap 3: Aanlevering aan de accountant

Werkt de ondernemer met een accountant, zet dan een pakket klaar (`reference/btw-aangifte.md`, onderdeel Accountantspakket): het overzicht per rubriek, de aansluiting, de lijst twijfelachtige boekingen met wat er nog nodig is, de ICP-lijst, en de vragen die alleen de accountant kan beantwoorden.

**Goedkeuringsmoment: niets gaat de deur uit zonder "ja".** Gaat het per mail, zet het dan als concept klaar in Gmail aan het adres van de accountant dat de ondernemer opgeeft of dat in eerdere mail staat; verzin nooit een adres. De ondernemer verstuurt.

## Stap 4: Jaarafsluiting (tax-season-organizer), alleen bij `jaar` of `beide`

Draai `tax-season-organizer` met de afgesloten cijfers over het boekjaar. Die maakt de jaarafsluiting en de voorbereiding voor de aangifte inkomstenbelasting (eenmanszaak, vof) of vennootschapsbelasting (bv).

- **Erin:** het afgesloten boekjaar uit stap 1, en het btw-overzicht van het laatste tijdvak uit stap 2.
- **Eruit:** het jaaroverzicht, de aansluiting van de btw-rekening over het hele jaar op de ingediende aangiften, en de vragenlijst voor de accountant.

Bij `beide` eerst de btw-aangifte, want die heeft de vroegste termijn, daarna de jaarafsluiting.

## Wat je niet doet

- **Maak geen btw-overzicht uit boeken die niet zijn aangesloten.** Dat is de hele reden dat dit een keten is.
- **Sluit een maand die al is afgesloten niet opnieuw af.** Controleer hem en ga door.
- **Geef geen fiscaal advies.** Elk stuk is voorbereiding en zegt dat in de kop.
- **Kies geen btw-tarief voor een product of dienst.** Welk tarief hoort, komt uit de administratie of wordt gevraagd; een afwijking is een melding.
- **Verstop geen aanname.** Tijdvak, KOR-status, open boekingen, aannames over verlegde btw: zet ze allemaal neer, zodat de accountant aan de knoppen kan draaien.
- **Voeg relaties niet automatisch samen.** "Jansen Installatie" en "Jansen Installatietechniek B.V." gaan als melding naar een mens.
- **Verzin geen btw-identificatienummer of KvK-nummer.** Ontbreekt het, dan is het een melding.
- **Dien nooit iets in.**

## Uitvoer

**Lever het pakket in de vorm die de ondernemer heeft vastgelegd, nooit standaard als markdownbestand.** Kijk naar `Output preference` in het blok `## Business context` (huisstijlregel, `../../shared/artifact-style.md`):

- **Visuele pagina (standaard):** maak de voorkant van het pakket als HTML-pagina in de huisstijl: het saldo volgens de administratie als eerste stat-tegel met de termijn erbij, het overzicht per rubriek als tabel, de twijfelachtige boekingen als rijen met een label, en de vragen voor de accountant. Open met de regel "geen fiscaal advies". De onderliggende stukken houden hun eigen vorm.
- **Voorkeur docx, md, notion of canva:** lever dezelfde inhoud in die vorm: een DOCX- of markdownbestand, een Notion-pagina via de koppeling (met een naam, nooit iets overschrijven) of een Canva-document via de Canva-koppeling (elke run een nieuw ontwerp met de datum in de naam; tabellen worden lijsten). Is Notion of Canva niet gekoppeld, val dan terug op de visuele pagina en zeg dat dat de reden is.
- **Beste vorm voor deze skill:** de visuele pagina. Dit is een controlepagina voor de ondernemer voordat het naar de accountant gaat of wordt ingediend.

Sluit af met een lijst volgende stappen: ontbrekende facturen of btw-nummers om op te vragen, aannames om te bevestigen, open boekingen die het bedrag kunnen veranderen, en de termijn.

Dan één korte afsluiting: het overzicht staat klaar, gemaakt uit afgesloten boeken. De logische volgende stap is "kasprognose": `cash-flow-snapshot` laat zien of de btw-betaling op de uiterste datum past. Ook in de buurt: "sluit de maand af" (`/close-month`) om het volgende kwartaal op aangesloten cijfers te houden, en "maak een rapport" (`report-builder`) om de btw-reservering over de tijd te volgen. Bied er hooguit drie aan, en sla een aanbod over dat de ondernemer deze sessie al heeft afgewezen.

## Referentiebestanden

- `reference/btw-aangifte.md`: indeling naar rubriek, controles, opgaaf ICP, KOR en het accountantspakket

## Een pakket gebruiken dat hier niet staat

De koppelingen in deze skill zijn de geteste routes, geen muur. Wil de ondernemer dat deze werkwijze een pakket gebruikt dat niet gekoppeld is of hier niet staat, bied dan `build-connector` aan. Die kijkt eerst in de officiële koppelingenlijst en koppelt anders via Zapier, en bouwt nooit zelf iets tegen een kale API. Is de koppeling er eenmaal, dan hoort het pakket bij deze skill zoals elke andere optionele koppeling, met dezelfde goedkeuringsmomenten.
