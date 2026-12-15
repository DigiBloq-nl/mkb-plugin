> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen

Bekende manieren waarop de skill business-pulse misgaat. Telkens een fout en een goed voorbeeld.

---

## Valkuil: het boekhoudpakket geeft een onverwachte toestand

**Waarom het ertoe doet:** een boekhoudkoppeling kan een leeg resultaat, een lopende synchronisatie of een aanmeldfout teruggeven zonder harde foutmelding. Wie stilte leest als "geen gegevens", laat het onderdeel Geld helemaal weg zonder het de ondernemer te vertellen. Die denkt dan dat zijn boekhouding niet gekoppeld is.

### ✗ Fout

```
Claude: [boekhoudpakket geeft een leeg antwoord]
        → slaat het onderdeel Geld stil over
        → de pols toont geen geldgegevens; de ondernemer denkt dat de koppeling er niet is
```

De ondernemer is 10 minuten bezig met opnieuw koppelen voordat hij doorheeft dat de koppeling er steeds was, alleen even in een tussentoestand.

### ✓ Goed

```
Claude: [boekhoudpakket geeft een leeg antwoord of een fout]
        → kop Geld staat er, met: "n.v.t.: Moneybird niet beschikbaar (synchronisatiefout of opnieuw aanmelden nodig)"
        → in de bijlage: "Niet beschikbare bronnen: Moneybird: leeg antwoord"
```

De ondernemer ziet het gat en kan zelf kiezen: opnieuw koppelen of verder met een gedeeltelijke pols.

---

## Valkuil: aanmeldfout van Gmail midden in de pols

**Waarom het ertoe doet:** de aanmelding bij Gmail hapert af en toe. Een kale aanmeldfout midden in de pols ziet eruit alsof alles kapot is en kost vertrouwen in de skill.

### ✗ Fout

```
Claude: [aanmeldfout Gmail tijdens het samenstellen]
        → "Fout: Gmail-authenticatie mislukt. Meld je opnieuw aan."
        → de pols stopt of toont de kale fout in de Aandachtslijst
```

De ondernemer ziet een kapotte tool, geen bruikbaar overzicht.

### ✓ Goed

```
Claude: [aanmeldfout Gmail]
        → maakt de pols af zonder Aandachtslijst
        → bijlage: "Gmail: aanmeldfout; Aandachtslijst deze keer niet beschikbaar"
        → alle andere onderdelen blijven zoals ze zijn
```

De pols levert nog steeds iets op. De ondernemer is op de hoogte, niet geschrokken.

---

## Valkuil: toestemming vragen voordat je gegevens ophaalt

**Waarom het ertoe doet:** de kern van deze skill is dat hij het werk doet zonder te vragen. Een ondernemer die de pols start, heeft het ophalen van gegevens daarmee al goedgekeurd. "Zal ik in je boekhouding kijken?" of "mag ik je mail lezen?" maakt het nut ongedaan en ondermijnt het vertrouwen in de skill als zelfstandige assistent.

### ✗ Fout

```
Ondernemer: "praat me even bij over de zaak"
Claude: "Zal ik in Moneybird je banksaldo opzoeken? En mag ik naar je pijplijn in HubSpot kijken?"
```

Drie extra rondes voordat er iets bruikbaars komt.

### ✓ Goed

```
Ondernemer: "praat me even bij over de zaak"
Claude: [start direct alle parallelle toolaanroepen]
        → toont de pols in één antwoord
```

---

## Valkuil: schrijven in Slack vraagt uitdrukkelijke bevestiging

**Waarom het ertoe doet:** een bericht in Slack verschijnt in kanalen die anderen lezen. Automatisch plaatsen zonder bevestiging kan de ondernemer in verlegenheid brengen of het team overspoelen.

### ✗ Fout

```
Claude: [aan het eind van de pols]
        "Ik heb dit in #algemeen gezet."
```

De ondernemer heeft nooit om een Slack-bericht gevraagd; nu heeft het hele team de financiële cijfers.

### ✓ Goed

```
Claude: [aan het eind van de pols]
        "Zal ik dit in Slack zetten? Zo ja, in welk kanaal?"
```

Schrijven in Slack gebeurt alleen na een concreet "ja, in kanaal ..." van de ondernemer. Neem het nooit aan.
