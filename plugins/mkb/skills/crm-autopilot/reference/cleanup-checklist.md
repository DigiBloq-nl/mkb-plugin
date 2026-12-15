> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Controlelijst opschonen

De velden die de skill `crm-autopilot` controleert bij het opschonen van een deal, plus het bewijs dat nodig is om elk punt te markeren. Dit loopt als de gebruiker zegt "ruim HubSpot op", "ruim Salesforce op" of "klopt deze deal nog", toegespitst op een bepaalde deal.

Loop elk punt af. Toon de bevindingen als lijst om te beoordelen; schrijf alleen wat de gebruiker goedkeurt.

**De veldnamen hieronder zijn die van HubSpot.** Bij Salesforce (als dat via `build-connector` gekoppeld is) lezen dezelfde controles deze velden op `Opportunity`, via de werkwijze discover → describe → dispatch_readonly in `salesforce-fields.md`:

| Controle | HubSpot | Salesforce |
|---|---|---|
| 1. Laatste activiteit | `notes_last_updated` | `LastActivityDate` (leeg = nooit iets vastgelegd) |
| 2. Volgende stap | `hs_next_step` | `NextStep` |
| 3. Fase | `dealstage` | `StageName`: alleen markeren, nooit schrijven |
| 4. Sluitdatum | `closedate` | `CloseDate` |
| 5. Bedrag | `amount` | `Amount`: alleen markeren, nooit schrijven |
| 6. Gekoppelde contacten | koppelingen van de deal | subquery `OpportunityContactRoles`; een ontbrekende persoon wordt eerst als `Contact` aangemaakt (of gemeld als bestaande niet-omgezette `Lead`) voordat een rol wordt voorgesteld |
| 7. Notities | notities op de deal | `Task`- en `Event`-records bij de opportunity; een verduidelijkende notitie is een nieuwe `Task` met `Status` = Completed, nooit een bewerking |

## 1. Datum laatste activiteit

**Controle:** is `notes_last_updated` van de deal ouder dan de meest recente echte interactie (mail of afspraak) met de gekoppelde contacten?

**Bewijs om te markeren:** een mailthread of agenda-afspraak in de laatste 14 dagen met een van de contacten van de deal, nieuwer dan `notes_last_updated`.

**Voorgestelde actie:** aanbieden om de ontbrekende activiteit vast te leggen. Markeer de deal zelf niet; het vastleggen van de activiteit werkt `notes_last_updated` automatisch bij.

## 2. Veld volgende stap (`hs_next_step`)

**Controle:** past de huidige `hs_next_step` nog bij wat er in de laatste mail of afspraak is afgesproken?

**Bewijs om te markeren:** het veld zegt "prijs sturen" en een latere mail laat zien dat de prijs verstuurd is. Of het veld is leeg en een recente afspraak legde uitdrukkelijk een volgende actie vast.

**Voorgestelde actie:** een nieuwe waarde voorstellen (of leeg als de stap gedaan is). Toon huidig → voorstel naast elkaar.

## 3. Dealfase (`dealstage`)

**Controle:** wijzen recente interacties erop dat de deal van fase is veranderd, bijvoorbeeld offerte verstuurd, contract getekend, verloren aan een concurrent?

**Bewijs om te markeren:** uitdrukkelijke taal in mail of afspraaknotities zoals "we gaan ermee verder", "we hebben getekend", "we hebben voor [concurrent] gekozen", of een verandering in hoe vaak er afspraken zijn.

**Voorgestelde actie:** **alleen markeren, nooit automatisch de fase wijzigen.** Laat het bewijs zien en laat de gebruiker beslissen.

## 4. Sluitdatum (`closedate`)

**Controle:** noemde de laatste mail of afspraak een aangepaste planning die botst met de huidige `closedate`?

**Bewijs om te markeren:** zinnen als "het schuift naar Q3", "we tekenen voor het eind van de maand" of "uitgesteld tot volgend kwartaal".

**Voorgestelde actie:** een nieuwe datum voorstellen. Toon huidig → voorstel.

## 5. Bedrag (`amount`)

**Controle:** noemde de laatste mail of afspraak een andere dealgrootte?

**Bewijs om te markeren:** een uitdrukkelijk aangepaste prijs in een mail over de prijs, een grotere omvang in een afspraak, of een kleinere omvang die de klant accepteerde.

**Voorgestelde actie:** een nieuw bedrag voorstellen. Toon huidig → voorstel. Let op exclusief of inclusief btw; vergelijk niet door elkaar.

## 6. Gekoppelde contacten

**Controle:** zitten er mensen in recente mails of afspraken met de contacten van de deal die zelf niet aan de deal gekoppeld zijn?

**Bewijs om te markeren:** iemand in de cc van een mail of een deelnemer aan een afspraak met hetzelfde domein als een bestaand contact van de deal, die niet bij de deal staat.

**Voorgestelde actie:** voorstellen de ontbrekende contact(en) aan de deal toe te voegen. Maak het contact eerst aan in het CRM als het nog niet bestaat (Salesforce: een `Contact`, daarna een `OpportunityContactRole`; allebei aangekondigd voor het schrijven).

## 7. Notities op orde

**Controle:** zijn er notities of activiteiten ouder dan 90 dagen die uitdrukkelijk in strijd zijn met de huidige stand van de deal?

**Bewijs om te markeren:** een notitie "klant is verloren" bij een deal die nog in een open fase staat, of een notitie met een verouderd contractbedrag.

**Voorgestelde actie:** een nieuwe notitie toevoegen die de huidige stand verduidelijkt. **Bewerk of verwijder de oude notitie nooit.** Toevoegen, de geschiedenis niet herschrijven.

## Opmaak van de uitvoer

Toon de bevindingen als genummerde lijst, elk punt met:
- Wat er gemarkeerd is
- Het bewijs (onderwerp van de mail plus datum, of titel van de afspraak plus datum)
- De voorgestelde actie (of "alleen markeren" bij fasewijzigingen)

Vraag daarna om goedkeuring per punt of in één keer. Schrijf alleen wat is goedgekeurd.
