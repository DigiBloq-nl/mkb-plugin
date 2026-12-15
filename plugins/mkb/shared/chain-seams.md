> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Naden in een keten

Elke fout hier komt pas aan het licht als een **keten** van begin tot eind
draait. Geen ervan zit in één losse skill, en daar gaat het om. Een keten is
niet de som van zijn stappen. Het zijn de overgangen ertussen, en daar zitten
de foute antwoorden.

Drie vormen, in de volgorde waarin ze toeslaan.

---

## 1. Twee skills, twee werelden, één getal

Een keten geeft een getal uit stap 1 door aan stap 2, zodat "beide helften op
hetzelfde getal sturen". Dat klopt als beide hetzelfde meten, en het is
rampzalig als dat niet zo is.

Zelfde kwartaal, zelfde bedrijf:

| Bron | Omzet Q2 2026 |
|---|---|
| Winst-en-verliesrekening uit het boekhoudpakket: het hele bedrijf | € 971.794 |
| Shopify: alleen de webshop | € 23.653 |

Shopify is **2,4%** van het bedrijf. Een koffiebranderij met vier cafés en een
groothandelstak verkoopt bijna niets online, en dat is normaal, niet kapot.

Geef nu het getal uit de boekhouding aan een groeiskill en vraag om het
rendement van marketing. De advertentie-uitgaven worden afgezet tegen
€ 971.794 omzet die de advertenties onmogelijk kunnen hebben opgeleverd. Een
campagne die echt 4,7 keer oplevert, meldt **194 keer**. Het getal is enorm,
vleiend en volledig verzonnen, en het is het getal waarmee de ondernemer het
budget voor het volgende kwartaal bepaalt.

**De regel.** Een totaal mag als *context* worden doorgegeven. Het mag nooit
de noemer worden van een verhouding die een skill berekent die een kleinere
wereld meet. Elke verhouding (rendement op uitgaven, conversie, omzet per
kanaal, aandeel per product) wordt berekend tegen de basis die dat kanaal echt
kan raken, en de uitvoer noemt beide:

> *"De online omzet was € 23.653 van de € 971.794 in dit kwartaal. Het
> advertentierendement hieronder is berekend op het online deel, want dat is
> de enige omzet die deze campagnes konden bereiken."*

Eén zin, en een lezer begrijpt het getal goed.

**Het signaal.** Een verhouding die een orde van grootte beter uitvalt dan de
branche ooit haalt. Kijk voordat je hem meldt wat er onder de streep is
gebruikt.

---

## 2. Een ritme dat niemand heeft ingesteld

Negen skills bieden aan iets terugkerend te maken. `/report-pack` bevestigt het
hardop: *"Opgeslagen. Dit draait elke eerste maandag van de maand."*

Er draait niets. **Deze plugin heeft geen planner.** Geen skill definieert er
een, er wordt geen voorziening van de omgeving genoemd, en het woord
"wekelijks" in een rapportdefinitie opslaan bewaart een stukje tekst; het maakt
op maandag niets wakker.

De fout is stil en traag. De ondernemer zegt ja, hoort "opgeslagen", en stopt
met het rapport zelf maken omdat het nu geregeld is. Er komt niets. Hij denkt
dat hij het gemist heeft, dan dat de plugin kapot is, en daar heeft hij gelijk
in. `/report-pack` noemt precies deze fout in zijn eigen tekst (*"een stille
maandag leest als een kapotte plugin, en de ondernemer verwacht het niet
meer"*) en veroorzaakt hem vervolgens.

**De regel.** Zeg nooit tegen een ondernemer dat een planning staat, tenzij er
echt iets is ingepland.

- **Als de omgeving echte geplande taken biedt**, maak er een en bevestig wat
  hij doet en wanneer: *"Staat. Maandag 07:00, en het verschijnt in deze
  chat."*
- **Als dat niet kan**, zeg dat eerlijk en bied het eerlijke alternatief: een
  terugkerende afspraak in de agenda die eraan herinnert, wat één regel kost en
  echt afgaat:

  > *"Ik kan dit niet uit mezelf op maandag draaien. Zal ik een terugkerende
  > afspraak op maandag 07:00 in je agenda zetten met 'draai het
  > rapportpakket'? Dan is het één bericht van jou en een halve minuut van
  > mij."*

- **Sla de definitie hoe dan ook op.** Dat deel werkt wel, en het maakt een
  nieuwe run kosteloos. Zie het patroon voor opgeslagen rapporten in
  `report-builder`, dat ook het geval van een alleen-lezen map eerlijk
  afhandelt.

Een ritme dat de ondernemer zelf start, is een echt product. Een ritme dat
nooit is ingesteld maar wel is beloofd, is een gebroken belofte met een lont
van twee weken.

---

## 3. Tijden die uren verkeerd staan

Geen skill in de bron had een regel over tijdzones, terwijl overzichten,
uitnodigingen en herinneringen allemaal tijden tonen.

Een voorbeeld laat zien waarom dat niet houdbaar is (de bron mat dit patroon
bij een Amerikaanse agenda; hier omgezet naar Nederland). Elke afspraak heeft een
offset van **+00:00** (UTC), terwijl het eigen veld `timeZone` zegt
**America/New_York** en de standaardzone van de agenda
**Europe/London** is. Het bedrijf zit in **Amsterdam**. Drie signalen, drie
verschillende antwoorden, bij elke afspraak.

Een 11:00 in die gegevens is in de winter 12:00 in Amsterdam. Een overzicht
dat de getoonde kloktijd overneemt, zit **een uur ernaast**, en wel in de
richting waardoor de ondernemer te laat komt.

Een overzicht op het verkeerde uur lezen is gênant. Dezelfde fout bij een
actie naar buiten is niet te herstellen: `hiring-screener` stuurt
uitnodigingen voor gesprekken, `lead-triage` blokkeert beltijd. Een kandidaat
met het verkeerde gesprekstijdstip is een verloren kandidaat, en geen excuus
maakt dat goed.

**De regel.**

1. **Stel de tijdzone van de ondernemer één keer vast en onthoud hem.** Vraag
   ernaar als hij niet bekend is (voor een Nederlands bedrijf meestal
   Europe/Amsterdam). Leid hem nooit af uit de standaardzone van de agenda;
   dat is de zone waarin het account is aangemaakt, niet waar het bedrijf
   zit.
2. **Vertrouw de offset in het tijdstempel, nooit de kloktijd.** De offset is
   eenduidig; een `timeZone`-label naast een offset die hem tegenspreekt, is
   een bijproduct en verliest.
3. **Reken om naar de zone van de ondernemer en toon de zone** zodra iets naar
   buiten gaat of er deelnemers zijn: "09:00 (Nederlandse tijd)". Let op de
   overgang tussen zomer- en wintertijd.
4. **Spreken de signalen elkaar tegen, zeg dat dan in plaats van te kiezen.**
   *"Je agenda slaat deze op in UTC maar heeft het label New York. Ik heb ze
   gelezen als 12:00 Nederlandse tijd. Even nakijken?"* Een benoemde
   tegenstrijdigheid kost tien seconden om te controleren. Een stille gok kost
   een afspraak.

---

## De gemeenschappelijke vorm

Dezelfde fout als in `absent-is-not-zero.md`, een niveau hoger. Daar werd een
gat in de data gelezen als een feit over het bedrijf. Hier wordt een getal dat
klopt in de wereld van de ene skill meegenomen naar die van een andere en daar
ook als waar gelezen.

**Vraag je af, voordat je iets over een naad doorgeeft, wat het mat, en of de
ontvangende skill hetzelfde meet.** Is het antwoord nee, dan gaat de waarde
nog steeds mee, maar als benoemde context, nooit als invoer voor een
berekening.

---

## Een planningstool die een volle dag als vrij meldt

`suggest_time` kan een dag als beschikbaar teruggeven terwijl er een echte
afspraak op staat. Alles wat dat antwoord vertrouwt, zou een tijd voorstellen
of boeken dwars over een bestaande afspraak heen, en de ondernemer merkt het
pas als hij dubbel geboekt staat.

**Stel nooit een tijd voor en boek nooit een tijd op basis van alleen het
antwoord van een suggestietool.** Lees de echte afspraken voor de kandidaatdag,
controleer of het tijdvak vrij is, en leg pas dan de tijd aan de ondernemer
voor. Dit komt bovenop de tijdzoneregel hierboven, niet in plaats daarvan:
bepaal eerst het uur via de offset, controleer daarna of het tijdvak echt vrij
is.
