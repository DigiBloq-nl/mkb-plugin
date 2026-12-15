> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Aanroepvormen per koppeling: parameters die makkelijk misgaan

**Gedeeld in de hele plugin.** Elke regel hieronder is een aanroep die mislukt
in de voor de hand liggende vorm en werkt in de juiste. Geen ervan is een bug;
het zijn vormen die de koppeling vereist en die de toolbeschrijving niet
duidelijk maakt. Lees de regel van een koppeling voor de eerste aanroep.

**Voor elke regel: welke ingang je aanroept.** Een koppeling kan twee keer
geregistreerd zijn: de eigen koppeling van de ondernemer en de kopie uit het
manifest van de plugin (`mkb:<sleutel uit het manifest>`, tools met het
voorvoegsel `mcp__plugin_mkb_`). Roep aan wat geautoriseerd is, en die van de
ondernemer als beide het zijn. Een geweigerde aanroep van de pluginkopie,
terwijl de eigen koppeling van de ondernemer werkt, betekent niet "niet
gekoppeld" en is geen reden om de terugvalroute van een skill te nemen of om
exports te vragen. De regel staat in `connector-neutrality.md`, "Eén
koppeling, twee registraties".

| Koppeling | Tool | Vorm die werkt |
|---|---|---|
| HubSpot | `get_crm_objects` | Neemt alleen expliciete object-ID's. Voor elke lijst of filter ("open deals", "contacten van deze maand") gebruik je `search_crm_objects` met filters, en daarna `get_crm_objects` als je de volledige records nodig hebt. |
| HubSpot | `query_crm_data` | Eén verplichte parameter, `sql`: een query in het HubSpot-dialect (één objecttype per query, geen JOINs, `hs_object_id` als id). Vrije tekst of een andere parameternaam mislukt met een kale foutmelding "Missing required field" die het veld niet noemt. Roep eerst `tool_guidance` aan (de eigen regel van de tool) en controleer veldnamen met `search_properties`; voor eenvoudige filters is `search_crm_objects` de makkelijkere weg. |
| Shopify | `get-inventory-levels` | Eén `productId` per aanroep; er is geen bulkopvraging. Loop door de producten die de run nodig heeft, en zeg hoeveel er zijn gelezen als de catalogus groot is. |

Voor Moneybird en Digibloq zijn nog geen valkuilen in aanroepvorm vastgesteld.
Neem toolnamen en parameters over uit de toollijst van de gekoppelde server,
niet uit dit bestand of uit je geheugen.

**Een regel toevoegen.** Als een aanroep mislukt op de vorm en slaagt bij een
nieuwe poging, voeg de regel dan hier toe en niet in één skill: elke skill die
de koppeling gebruikt, krijgt de oplossing in één keer. Houd het bij de vorm;
valkuilen in gedrag horen in het valkuilenbestand van de koppeling
(`boekhoudpakket-valkuilen.md`, `gmail-inbox-traps.md`).
