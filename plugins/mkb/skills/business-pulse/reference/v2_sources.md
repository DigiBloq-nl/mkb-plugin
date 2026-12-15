> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Meer bronnen

Twee extra poten onder dezelfde pols. De pols bouwt nog steeds op wat er gekoppeld is en wordt netjes kleiner als er minder is.

---

## Shopify

Voor een webwinkel is dit het verschil tussen een pols die hun dag beschrijft en een die dat niet doet.

| Ophalen | Voedt onderdeel |
|---|---|
| Bestellingen en omzet, vandaag en de afgelopen 7 dagen | Omzet en verkoop |
| Verzendstatus | Aandachtslijst: niet verzonden na de beloofde termijn is het meest bruikbare punt in de pols |
| Terugbetalingen en retouren | Aandachtslijst |
| Lage voorraad bij producten die lopen | Aandachtslijst |

Niet verzonden bestellingen na de beloofde termijn horen bovenaan. Ze zijn tijdgevoelig, ze worden klachten, en geen ander onderdeel laat ze zien.

---

## Het boekhoudpakket: Digibloq, Moneybird, Xero of Zoho Books

Welk pakket gekoppeld is, is de leidende bron voor geld, omzet en debiteuren, en de pols geeft het getal dat de ondernemer of zijn boekhouder ook ziet. e-Boekhouden en Exact Online doen op dezelfde manier mee als ze via `build-connector` of een export binnenkomen. Pakketten zijn gelijkwaardig (`../../../shared/connector-neutrality.md`): geen enkel pakket gaat voor. Dezelfde kerncijfers, dezelfde onderdelen; alleen de tools verschillen (`data_sources.md`).

**Twee pakketten gekoppeld: lees beide, tel uit één.** Vraag welke de leidende bron is, zeg in de bijlage welke, en haal banksaldo, omzet en debiteurentotaal uit die ene. De andere levert alleen wat alleen hij heeft.

---

## De regel tegen dubbeltellen

De pols kan omzet op drie plekken zien: het boekhoudpakket, een betaalprovider en een webwinkel.

**Kies één omzetbron en zeg welke.** Optellen blaast het getal op, soms tot meer dan het dubbele, en een ondernemer die dat ziet, vertrouwt de hele pols niet meer.

Volgorde: eerst het boekhoudpakket (welk ook gekoppeld is; bij twee de bron die de ondernemer als leidend heeft aangewezen), dan de betaalprovider, dan de webwinkel. Alles onder de gekozen bron levert detail (verdeling per kanaal of product, timing van uitbetalingen), geen totalen.

```
Omzet: € 43.200 deze maand tot nu toe (bron: Moneybird; Shopify gebruikt voor de productmix)
```

### Ook één bron kan dubbel tellen

Eén bron kiezen is niet genoeg. Rapporten met omzet per klant kunnen voor een klant met onderliggende klanten of projecten twee regels geven: een samenvattende regel voor de hoofdklant en een aparte totaalregel met precies hetzelfde bedrag. In de Engelse bron is dit gemeten op een Amerikaans pakket; voor Digibloq, Moneybird, e-Boekhouden en Exact Online is het nog niet nagemeten (`../../../shared/boekhoudpakket-valkuilen.md`).

Een klant komt dan twee keer voor in elke ranglijst die direct op die regels is gebouwd, een keer onder zijn eigen naam en een keer als "Totaal voor" die naam, en elk concentratiecijfer dat daaruit volgt, is te hoog.

Laat regels die in hun metadata als totaal zijn gemarkeerd weg voordat je rangschikt of optelt. Houd de samenvattende regel van de hoofdklant. Bij elke administratie die met projecten of onderliggende klanten werkt (in de bouw en installatietechniek de meeste) is dit anders een gegarandeerde fout.

---

## Vaste momenten

| Moment | Wanneer | Vorm |
|---|---|---|
| Maandag | Begin van de week | Volledige pols, vooruitkijkend. Wat komt eraan, wat vraagt aandacht |
| Vrijdag | Eind van de week | Terugblik. Wat bewoog, wat is binnen, wat schoof op |

Zelfde skill, ander kader.

**Het zijn echt twee verschillende documenten.** Maandag begint met de afspraken van de week en het ene belangrijkste ding om aan te pakken. Vrijdag begint met wat er werkelijk gebeurde tegenover wat er verwacht werd. Een vrijdagterugblik die leest als een maandagoverzicht, is een maandagoverzicht op de verkeerde dag.

Bied een vast ritme één keer aan, na een pols waar de ondernemer iets aan had. Vraag het niet twee keer.
