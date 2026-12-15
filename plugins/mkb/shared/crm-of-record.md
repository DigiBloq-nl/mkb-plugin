> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Eén leidend CRM

Dezelfde regel als voor de boekhouding, toegepast op het CRM: **een bedrijf
heeft één CRM, en skills lezen dat, niet twee door elkaar.** HubSpot,
Monday.com en Zoho CRM zijn gelijkwaardig (`connector-neutrality.md`); wat
gekoppeld is, is het leidende CRM. Zijn er twee gekoppeld, dan wijst de
ondernemer er een aan (de meerkeuzevraag in stap 5 van de router), zegt de
skill welke, en leest hij alleen die voor de leadpool en de totalen van de
pijplijn. Twee CRM's samengevoegd geven dubbele contacten, dubbel getelde
pijplijn en een bellijst met dezelfde persoon er twee keer op.

Een ander CRM (bijvoorbeeld een Nederlands pakket of Salesforce) kan via
`build-connector` worden gekoppeld; daarna geldt dezelfde regel.

**Controleer de organisatie voordat een record meetelt in een antwoord.**
`getOrganization` van Zoho geeft de bedrijfsnaam; komt die niet overeen met
het bedrijf waarvoor je werkt, stop dan en zeg dat, in plaats van de pijplijn
van een ander bedrijf te rapporteren.

**Een inlogmelding is geen storing.** Probeer één goedkope leesactie voordat
je een CRM onbereikbaar verklaart en terugvalt op CSV.

---

## Veldentabel: HubSpot en Zoho CRM

Deze twee leggen leads verschillend vast, en dat verschil telt meer dan de
veldnamen. Monday.com heeft geen leadobject; de opzet met een bord als CRM
staat in de tekst van de skill crm-autopilot.

| Wat de skill nodig heeft | HubSpot | Zoho CRM |
|---|---|---|
| De leadpool | Contacten met filter `lifecyclestage` = `Lead`/`MQL` | **De module `Leads`**: een aparte module, geen fase van een contact |
| Leadstatus | `hs_lead_status` (zonder `Unqualified`) | `Lead_Status` (zonder `Not Qualified` / `Junk Lead`) |
| Bedrijf | Een **gekoppeld bedrijfsrecord**: een tweede stap | **`Company`, een gewoon veld op de lead zelf**: geen extra stap |
| Herkomst | `hs_analytics_source` | `Lead_Source` |
| Laatste contact | `notes_last_contacted` | `Last_Activity_Time`: **gevuld bij Deals, vaak leeg bij Leads** (zie hieronder) |
| Aangemaakt | `createdate` | `Created_Time` |
| Deals | Deals: `dealname`, `dealstage`, `amount`, `closedate` | Deals: `Deal_Name`, `Stage`, `Amount`, `Closing_Date` |
| Bedrijf bij de deal | gekoppeld bedrijf | `Account_Name` (een verwijzing: lees `.name`) |
| Activiteit vastleggen | notitie op de tijdlijn van het contact | een record in `Calls` / `Tasks`, of een Note |
| Vrij zoeken | `search_crm_objects` | `searchRecords`, of `executeCOQLQuery` voor alles wat selectief is |

### Het ene structurele verschil dat je moet kennen

**In Zoho heeft een lead zijn eigen bedrijfsnaam.** HubSpot heeft het
gekoppelde bedrijfsrecord van het contact nodig om de bedrijfsfit te scoren,
en als die koppeling ontbreekt, scoort die dimensie stilletjes vlak. Het
platte veld `Company` van Zoho betekent dat de bedrijfsfit direct van de lead
te lezen is. Waar Zoho het leidende CRM is, is de bedrijfsfit dus *betrouwbaarder*,
niet minder.

### Twee dingen die leeg of identiek kunnen zijn

Beide maken een dimensie vlak als je het veld vertrouwt:

- **`Last_Activity_Time` kan leeg zijn bij elke open lead** terwijl het bij
  elke deal gevuld is. Is dat zo, dan hebben de dimensies recentheid en
  betrokkenheid niets om op te rangschikken en vallen de scores samen: dezelfde
  vlakke score die HubSpot uit een andere richting kreeg. Zeg dat de signalen
  leeg zijn in plaats van de volgorde als rangorde te presenteren, en leun op
  de controle in de mailbox.
- **Elke open lead kan tot op de seconde dezelfde `Created_Time` hebben**: een
  stempel van een bulkimport, geen twaalf leads die tegelijk binnenkwamen. De
  leeftijd van een lead die daarop is berekend, zegt niets. Het is dezelfde
  valkuil als `createdate` bij HubSpot en `createdAt` bij Shopify: **de datum
  waarop een record is geïmporteerd, is niet de datum waarop de relatie
  begon.** Controleer of tijdstempels verdacht identiek zijn voordat je iets op
  leeftijd scoort.

### COQL heeft een WHERE nodig

`select Deal_Name, Amount from Deals limit 12` mislukt met
`SYNTAX_ERROR: missing clause`. Elke COQL-query heeft een `where` nodig, dus
geef een ruime (`where Amount > 0`, `where Lead_Status != 'Not Qualified'`) in
plaats van aan te nemen dat de query verkeerd is opgebouwd.

### Omgezette leads

Zoho zet een lead om in Contact + Account + Deal, en het origineel verlaat de
open pool. Geef `converted=false` mee (de standaard) als je een werklijst van
leads ophaalt, anders verschijnt een gewonnen klant weer als iemand om te
bellen.

### Wat Zoho niet vervangt

Zoho CRM bevat contacten, leads, deals en activiteit. Het is **geen**
vervanging voor een mailkoppeling, een agenda of een omzetbron. Een skill die
mailcontext of vrije tijdvakken nodig heeft, heeft nog steeds Gmail en
Agenda nodig, welk CRM er ook achter zit.
