> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen

Manieren waarop het misgaat. Een aantal ervan gaat over beveiliging, en de ondernemer denkt aan geen van alle.

---

## Valkuil: de ondernemer een wachtwoord laten plakken

**Waarom het ertoe doet:** de ernstigste fout in deze skill. Een wachtwoord in een gesprek is een inloggegeven op een plek waar het nooit hoorde, en het geeft meestal veel meer toegang dan de koppeling nodig heeft.

### Fout

```
Wat zijn je inloggegevens voor je planningspakket? Dan zet ik de koppeling op.
```

### Goed

```
Hiervoor is een API-token met alleen leesrechten nodig, niet je login. Maak er
een aan in de instellingen van je pakket (meestal onder Instellingen, API) en
voeg hem toe via de instellingen van de koppeling. Plak hem niet hier.
```

Alleen tokens en OAuth. Biedt een systeem niets anders dan aanmelden met een wachtwoord, zeg dat dan en laat de ondernemer beslissen met die kennis, in plaats van er omheen te werken.

Welk soort inloggegeven ook: het gaat in de eigen opslag voor inloggegevens van het platform, nooit in een bestand, een prompt of een URL, en het komt nooit in de uitvoer (`../../../shared/personal-data.md`).

---

## Valkuil: de eigen login van de ondernemer gebruiken in plaats van een aparte koppelgebruiker

**Waarom het ertoe doet:** toegang die aan de persoonlijke login van de ondernemer hangt, is later niet in te trekken zonder hem uit zijn eigen account te sluiten.

### Fout

De koppeling maken met de eigen gebruikersnaam en het wachtwoord van de ondernemer, of met zijn persoonlijke OAuth-sessie, omdat dat het account is dat toevallig openstaat.

### Goed

Maak waar het platform het toelaat een aparte koppelgebruiker (of een token met beperkte rechten die daaraan vastzit) voor de koppeling. De toegang is later in te trekken zonder de eigen login van de ondernemer aan te raken.

---

## Valkuil: een koppeling maken voordat je zegt waar hij bij kan

**Waarom het ertoe doet:** een ondernemer die niet weet wat een koppeling kan zien of doen voordat hij wordt gemaakt, kan er niet echt ja tegen zeggen.

### Fout

Eerst koppelen, de reikwijdte alleen noemen als ernaar wordt gevraagd.

### Goed

```
Voor de Zapier-koppeling moet je planningspakket in je Zapier-account
gekoppeld zijn. Hij ziet werkbonnen en klanten. Hij kan niets wijzigen en ziet
geen facturatie.

Koppel het in Zapier onder Apps, en meld je daar direct aan; plak hier geen
wachtwoord.
```

---

## Valkuil: meer toegang vragen dan het werk nodig heeft

**Waarom het ertoe doet:** een koppeling met schrijfrechten op het leidende systeem (bijvoorbeeld de boekhouding) kan schade doen die de ondernemer niet kan terugdraaien en zelfs niet opmerkt.

### Fout

Volledige toegang vragen omdat dat makkelijker is dan het minimum uitzoeken.

### Goed

```
Alleen lezen is hiervoor genoeg: hij hoeft alleen werkbonnen te zien. Wil je
later dat hij ze ook aanmaakt, dan is dat een aparte wijziging en dan zet ik er
goedkeuringsmomenten bij.
```

Smalle rechten, in gewone woorden gezegd, voordat er iets wordt aangemaakt.

---

## Valkuil: bouwen voordat je hebt gekeken

**Waarom het ertoe doet:** een uur bouwen aan iets wat al bestond, is een uur waarvoor de ondernemer niets kreeg.

### Fout

Direct een Zapier-koppeling gaan maken, of erger, eigen code schrijven tegen de REST-API van de tool.

### Goed

Kijk eerst in de lijst met koppelingen van Claude en het MCP-register, dan Zapier, dan vaste exports. Meld de uitkomst, bouw dan; en het bouwen is de Zapier-koppeling, nooit met de hand geschreven API-code.

---

## Valkuil: een grenzeloze afbakening

**Waarom het ertoe doet:** "Koppel mijn ERP" heeft geen definitie van klaar. Het wordt een project, loopt vast, en de ondernemer concludeert dat het hele vermogen niet werkt.

### Fout

"Koppel mijn ERP" als eis aannemen.

### Goed

```
Wat zou je er als eerste mee doen? Is het "open werkbonnen zien in mijn
ochtendoverzicht", dan is dat vanmiddag te bouwen. Het hele systeem is een
groter gesprek.
```

Begin met één gegevensstroom die één ding vrijmaakt.

---

## Valkuil: het abonnement niet controleren

**Waarom het ertoe doet:** API-toegang zit vaak alleen in duurdere abonnementen. Bouwen tegen een API die de ondernemer niet mag gebruiken, is een verloren middag, en dat gebeurt vaak.

### Fout

De documentatie lezen, de koppeling bouwen en bij het testen ontdekken dat de aanroep voor het token 403 geeft.

### Goed

```
Eén ding voordat ik bouw: volgens de documentatie van je pakket zit
API-toegang alleen in bepaalde abonnementen. Welk abonnement heb je?
```

Noem alleen een abonnementsnaam als je die in de documentatie van de leverancier hebt gelezen.

---

## Valkuil: meer betrouwbaarheid beloven dan er is

**Waarom het ertoe doet:** een eigen koppeling is geen officiële koppeling van de leverancier. Een ondernemer die denkt van wel, gaat niet zoeken als zijn gegevens stilletjes verouderen.

### Fout

```
Klaar, je planningspakket is gekoppeld.
```

### Goed

```
Gekoppeld. Goed om te weten hoe dit kan stukgaan:
  - Het token verloopt na de termijn die het pakket hanteert. Ik meld het
    voordat het zover is.
  - Verandert de leverancier zijn API, dan werkt dit niet meer. Zonder
    waarschuwing van hun kant.
  - Staan er ooit nul werkbonnen en lijkt dat niet te kloppen, dan ligt het
    waarschijnlijk hieraan, niet aan je gegevens.
```

De derde regel is de belangrijkste. Daarmee leert de ondernemer de storing herkennen in plaats van een fout antwoord te vertrouwen.

---

## Valkuil: stil falen

**Waarom het ertoe doet:** een koppeling die ophoudt te werken zonder het te zeggen, levert zelfverzekerd foute uitvoer. Het ochtendoverzicht toont geen open werkbonnen en de ondernemer gelooft het (`../../../shared/absent-is-not-zero.md`).

### Fout

Een leeg resultaat teruggeven als het ophalen mislukt.

### Goed

Maak onderscheid tussen "geen records" en "kon niet ophalen", en laat het tweede zien:

```
Werkbonnen: niet beschikbaar. Het planningspakket gaf een aanmeldfout. Dit is
een probleem met de koppeling, geen lege wachtrij.
```

Controleer bij vaste exports de leeftijd van het bestand. Is het ouder dan de verwachte tussenpoos, zeg dat dan.

---

## Valkuil: een schrijvende koppeling zonder goedkeuringsmoment

**Waarom het ertoe doet:** een koppeling die het leidende systeem zonder toezicht kan wijzigen, kan schade doen die wekenlang niemand opmerkt.

### Fout

Schrijfrechten bouwen omdat de ondernemer erom vroeg, zonder goedkeuringsmoment.

### Goed

Elke schrijfactie krijgt een goedkeuringsmoment, en dat zegt wat er verandert:

```
Hiermee zet ik WB-4471 op afgerond met vandaag als sluitdatum.
Bevestigen?
```

Dit geldt wat de ondernemer ook vroeg. Het is geen voorkeur.

---

## Valkuil: een onverwachte rekening van Zapier

**Waarom het ertoe doet:** Zapier rekent per taak af. Een ondernemer die een onverwachte maandrekening ontdekt, geeft de koppeling de schuld, en terecht.

### Fout

De Zapier-koppeling bouwen en niets over kosten zeggen.

### Goed

```
Dit loopt via Zapier: ongeveer 40 taken per dag bij jouw volume. Kijk op de
prijspagina van Zapier welk abonnement daarbij hoort en wat het nu kost. Prima
als het dat waard is, maar goed om eerst te weten.
```

Noem geen prijs uit je geheugen; lees de actuele prijspagina of laat de ondernemer hem bekijken.

---

## Valkuil: slim boven saai kiezen

**Waarom het ertoe doet:** de ondernemer kan niets repareren. Een slimme koppeling die in november stukgaat, is erger dan een saaie die nooit stukgaat.

### Fout

Een noodoplossing op schermniveau bouwen omdat die automatischer is dan een wekelijkse export.

### Goed

```
Ik zou dit kunnen automatiseren door hun webscherm te bedienen, maar dat gaat
stuk zodra ze de pagina veranderen en je krijgt geen waarschuwing.

Kun je in plaats daarvan één keer per week de CSV exporteren? Minder slim,
werkt volgend jaar nog.
```

De handmatige stap aanraden is vaak de juiste keuze, en ondernemers waarderen het dat je zegt welke wat is.
