> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Salesforce-objecten, velden en activiteitstypes

De Salesforce-objecten en velden die de skill `crm-autopilot` leest en schrijft,
en hoe hij ze bereikt. Alleen de velden hier vallen binnen deze skill; al het
andere in de organisatie blijft onaangeroerd.

**Herkomst van deze namen.** API-namen van standaardobjecten, plus het
toolcontract van Headless 360 dat Salesforce publiceerde. Een operatienaam die
`discover` teruggeeft, gaat altijd voor op dit bestand.

---

## Hoe de koppeling werkt

Salesforce wordt bereikt via de Headless 360-server, die de ondernemer zelf als
eigen koppeling toevoegt (bijvoorbeeld via `build-connector`). Die heeft een
adres per organisatie en een eigen OAuth-client, en staat daarom niet in
`.mcp.json` van deze plugin. Hij biedt vier tools, en elke stap in deze skill
volgt dezelfde drie stappen:

1. `discover`: zeg in gewone woorden wat je nodig hebt ("find a contact by
   email", "open opportunities with no recent activity", "log a completed
   call"). Je krijgt gerangschikte operaties terug.
2. `describe`: de operatie die je kiest. Lees de parameters en eventuele
   stappen op volgorde voordat je aanroept. Sla dit nooit over: de
   parameternamen zijn die van de operatie, niet die van dit bestand.
3. `dispatch_readonly` voor elke leesactie; `dispatch` alleen voor de ene
   schrijfactie die de ondernemer goedkeurde. `dispatch` draait als de
   ingelogde gebruiker met diens rechten, en er is geen operatie om te
   verwijderen, wat past bij het eerste goedkeuringsmoment van deze skill.

Notities over de vorm van aanroepen staan in `../../../shared/connector-call-shapes.md`.

---

## Contacten: schrijven (`Contact`)

| Veld | Gebruik |
|---|---|
| `Email` | Belangrijkste sleutel voor opzoeken en ontdubbelen. Altijd invullen bij aanmaken. |
| `FirstName` | Uit de mailhandtekening of agenda-uitnodiging als die er is. |
| `LastName` | Verplicht in Salesforce. Uit de handtekening of uitnodiging; is het onbekend, vraag het dan voordat je aanmaakt. Verzin er geen. |
| `AccountId` | Alleen invullen als het bedrijf ondubbelzinnig is (een bestaand Account dat bij het maildomein past). Anders leeg laten en dat zeggen. |

Schrijf geen andere contactvelden. `OwnerId`, `LeadSource` en eigen (custom)
velden beheert de gebruiker.

## Contacten: lezen (om op te zoeken)

| Veld | Gebruik |
|---|---|
| `Email` | Zoeksleutel. Salesforce vergelijkt mailadressen hoofdletterongevoelig. |
| `FirstName` · `LastName` · `Account.Name` | Getoond aan de ondernemer als het dubbelzinnig is. |
| `Id` | De `WhoId` op elke activiteit die bij deze persoon wordt vastgelegd. |

Een persoon kan bestaan als `Lead` in plaats van `Contact` (niet omgezet). Zoek
in beide op mailadres, met `IsConverted = false` aan de kant van Lead; de rij van
een omgezette lead blijft bestaan en zou anders naast het Contact waarin hij
veranderde ook overeenkomen. Een overeenkomst met een niet-omgezette `Lead`
wordt als lead gemeld, en de activiteit wordt vastgelegd met `WhoId` = de `Id`
van de lead **en zonder `WhatId`**: Salesforce weigert een activiteit die een
Lead en een Opportunity tegelijk noemt. Zeg dat de deal niet is ingevuld en dat
hij gekoppeld wordt zodra de lead is omgezet.

## Opportunities: lezen (alle routes voor opschonen en opzoeken)

| Veld | Gebruik |
|---|---|
| `Name` | Getoond aan de ondernemer; vage overeenkomst met het onderwerp van de mail of de titel van de afspraak |
| `StageName` | Alleen lezen bij opschonen: afwijkingen markeren, nooit wijzigen |
| `Amount` | Lezen bij opschonen; markeren als recente mail of een afspraak op een wijziging wijst |
| `CloseDate` | Lezen bij opschonen; markeren als die in het verleden ligt bij een open opportunity |
| `NextStep` | Lezen, en wijzigingen voorstellen bij opschonen |
| `OwnerId` → `Owner.Name` | Getoond aan de ondernemer; nooit gewijzigd |
| `IsClosed` | Filter voor de open pijplijn |
| `LastActivityDate` | Stille deals vinden. Gezet door afgeronde Tasks en Events; **leeg bij een record waarop nooit activiteit is vastgelegd**. Behandel leeg als de stilste deal, niet als "geen gegevens" |
| `OpportunityContactRoles` (subquery) | Of de deelnemers aan mail of afspraak bij de opportunity horen. Een onderliggend object, geen kolom: `SELECT Id, (SELECT ContactId, Role FROM OpportunityContactRoles) FROM Opportunity WHERE Id = ...` |

## Opportunities: schrijven (alleen route opschonen, met goedkeuring)

| Veld | Regel |
|---|---|
| `NextStep` | Voorgesteld uit de gevonden volgende stap; alleen geschreven na goedkeuring |
| `CloseDate` | Voorgesteld als het bewijs een datum noemt; alleen geschreven na goedkeuring |
| `StageName`, `Amount` | **Nooit geschreven door deze skill.** Markeren en laten liggen; de fase bepaalt de prognose die de ondernemer aan anderen rapporteert |

Maak nooit een Opportunity aan zonder dat erom gevraagd is. Sluit er nooit een.

## Activiteiten: schrijven

| Activiteit | Object | Velden |
|---|---|---|
| Gesprek | `Task` | `Subject`, `Description` (de samenvatting, nooit het verslag), `ActivityDate` (de echte datum), `Status` = Completed, `TaskSubtype` = Call, `WhoId` (contact of lead), `WhatId` (opportunity) |
| Mail | `Task` | Hetzelfde, `TaskSubtype` = Email |
| Afspraak | `Event` | `Subject`, `Description`, `StartDateTime` en `EndDateTime` (de echte tijden), `WhoId`, `WhatId` |

`WhoId` neemt een `Id` van een Contact of Lead; `WhatId` neemt een `Id` van een
Opportunity of Account. Elk kan alleen staan: een activiteit alleen bij een deal
(`WhatId` ingevuld, geen `WhoId`) is geldig, en een activiteit alleen bij een
contact ook. De enige beperking is dat een Lead als `WhoId` een lege `WhatId`
vereist. Een activiteit zonder beide is wees en onzichtbaar vanaf de deal; kan
de deal niet gevonden worden, leg dan vast bij het contact en zeg dat de deal
niet is ingevuld.

## Regels voor koppelingen tussen records

- Een contact komt bij een opportunity via `OpportunityContactRole`; stel voor
  een deelnemer toe te voegen die in de mail of afspraak zat maar niet bij de
  opportunity staat, en voeg nooit stilletjes toe.
- Het bedrijf van een contact is `AccountId`. Past het maildomein bij precies
  één Account, stel dat dan voor; past het bij geen of bij meerdere, laat het
  leeg en zeg dat.

---

## Wat de Salesforce-route hier niet kan

- **Verwijderen.** Er bestaat geen operatie voor; de skill wilde er ook nooit een.
- **Willekeurige joins in één leesactie.** SOQL dekt opzoeken in bovenliggende
  records (contact → account, opportunity → account) en één niveau subquery op
  onderliggende records (de contactrollen van een opportunity); alles wat
  breder is, zijn twee leesacties, en het rapport zegt dat.
- **De eigen rechten van de gebruiker omzeilen.** `dispatch` draait als de
  ingelogde ondernemer. Een veld dat hij in Salesforce niet mag bewerken, kan
  hier ook niet bewerkt worden, en de fout wordt zo gemeld, niet als fout van
  de plugin.
