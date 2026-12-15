> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# HubSpot-velden en activiteitstypes

De HubSpot-objecten, eigenschappen en activiteitstypes die de skill `crm-autopilot` leest en schrijft. Alleen de velden hier vallen binnen deze skill; al het andere in HubSpot blijft onaangeroerd.

## Contacten: schrijven

| Veld          | Gebruik                                                                                |
|---------------|----------------------------------------------------------------------------------------|
| `email`       | Belangrijkste sleutel voor opzoeken en ontdubbelen. Altijd invullen bij aanmaken.      |
| `firstname`   | Uit de mailhandtekening of agenda-uitnodiging als die er is. Leeg laten als onbekend.  |
| `lastname`    | Uit de mailhandtekening of agenda-uitnodiging als die er is. Leeg laten als onbekend.  |
| `company`     | Uit het domein van de handtekening of de organisatie in de agenda als die er is.       |

Schrijf geen andere contacteigenschappen. Eigenaar, lifecycle stage en leadbron beheert de gebruiker zelf; nooit overschrijven. Dat geldt ook voor afmeldingen (`hs_email_optout`): lees ze, overschrijf ze nooit.

## Contacten: lezen (om op te zoeken)

| Veld          | Gebruik                                                            |
|---------------|--------------------------------------------------------------------|
| `email`       | Zoeksleutel. Exacte overeenkomst, hoofdletterongevoelig.           |
| `firstname` · `lastname` · `company` | Getoond aan de gebruiker als het dubbelzinnig is. |
| `hs_object_id`| Gebruikt om te koppelen aan deals en activiteiten.                 |
| `hs_email_optout` | Afgemeld voor mail: geen opvolgmail klaarzetten.               |

## Deals: lezen (alle routes voor opschonen en opzoeken)

| Veld                        | Gebruik                                                  |
|-----------------------------|----------------------------------------------------------|
| `dealname`                  | Getoond aan de gebruiker; gebruikt voor een vage overeenkomst met het onderwerp van mail of afspraak |
| `dealstage`                 | Alleen lezen bij opschonen: afwijkingen markeren, nooit wijzigen |
| `amount`                    | Lezen bij opschonen; markeren als recente mail of een afspraak op een wijziging wijst |
| `closedate`                 | Lezen bij opschonen; markeren als verouderd              |
| `hs_next_step`              | Lezen en wijzigingen voorstellen bij opschonen           |
| `hubspot_owner_id`          | Getoond aan de gebruiker; nooit gewijzigd                |
| `notes_last_updated`        | Gebruikt om stille deals te vinden. Dit is de "Last Activity Date" van HubSpot op het dealobject. Er is geen eigenschap `hs_lastactivitydate`; zoek er niet naar |
| Gekoppelde contacten        | Gebruikt om te bepalen of deelnemers aan recente mail of afspraken bij de deal horen |

## Deals: schrijven (alleen route opschonen, met goedkeuring)

| Veld            | Regel                                                            |
|-----------------|------------------------------------------------------------------|
| `hs_next_step`  | Wijziging voorstellen; alleen schrijven na uitdrukkelijke goedkeuring |
| `closedate`     | Wijziging voorstellen; alleen schrijven na uitdrukkelijke goedkeuring |
| `amount`        | Wijziging voorstellen; alleen schrijven na uitdrukkelijke goedkeuring |
| Contactkoppeling | Voorstellen om ontbrekende deelnemers aan de deal toe te voegen; alleen schrijven na goedkeuring |

**Schrijf nooit** `dealstage`, `pipeline`, `hubspot_owner_id` of een eigen (custom) eigenschap bij opschonen. Die beheert de ondernemer.

## Activiteiten: schrijven

| Activiteitstype                | Gebruikt door  | Ingevulde velden                                                         |
|--------------------------------|----------------|--------------------------------------------------------------------------|
| Mail (`EMAIL`)                 | Route mail     | `hs_email_subject` (onderwerp van de thread), `hs_email_text` (samenvatting, niet de volledige thread), `hs_timestamp` (tijd van het laatste bericht), gekoppelde contact(en) en deal |
| Gesprek (`CALL`)               | Route gesprek  | `hs_call_title` (titel van de afspraak), `hs_call_body` (samenvatting), `hs_call_duration` (uit de agenda), `hs_timestamp` (begin van de afspraak), gekoppelde contact(en) en deal |
| Notitie (`NOTE`)               | Route opschonen | `hs_note_body` (om iets te markeren voor later dat niet in een veldwijziging past) |

Gebruik de standaardwoorden van HubSpot voor engagements. Verzin geen eigen activiteitstypes.

## Regels voor koppelingen tussen records

- Elke activiteit wordt gekoppeld aan de deal EN aan minstens één contact.
- Wordt er tijdens het vastleggen een contact aangemaakt, koppel het dan in dezelfde handeling aan de deal, zodat de activiteit op de tijdlijn van zowel het contact als de deal verschijnt.
- Koppel tijdens het vastleggen van een activiteit geen contact aan een deal, tenzij het contact echt deelnam aan die mailthread of afspraak.
