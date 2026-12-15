> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Bouwroutes

Opties in volgorde van voorkeur. Kies de saaie: de ondernemer kan een slimme koppeling die in november uitvalt niet repareren.

**Er is geen bouwroute direct op een API.** Ook als een tool een nette, gedocumenteerde REST-API heeft, bouw je er geen koppeling met de hand tegenaan: die code wordt dan het onderhoud van het bedrijf (tokens, limieten, stille wijzigingen bij de leverancier) en niemand hier gaat dat onderhouden. Heeft de lijst met koppelingen van Claude niets, dan is Zapier de bouwroute.

---

## 1. Bestaande koppeling van Claude of MCP-server

**Wanneer:** er staat er een in de lijst met koppelingen van Claude (of in het MCP-register) en die dekt de behoefte.

Altijd de eerste keuze. Iemand anders onderhoudt hem, hij overleeft API-wijzigingen bij de leverancier, en er is niets eigens wat kan stukgaan.

In deze plugin hebben onder meer Digibloq, Moneybird, Xero en Zoho Books (boekhouding), PayPal en Stripe (betalen) en Shopify (webwinkel) zo'n koppeling (`plugins/mkb/.mcp.json`).

Werk: installeren, aanmelden, rechten controleren. Meestal een paar minuten.

---

## 2. Zapier-koppeling

**Wanneer:** niets in de lijst, en de tool is een van de duizenden apps op Zapier. Dit is de bouwroute als de lijst niets heeft; hoe het werkt, staat in `use-zapier.md`.

Goed voor: "als er een werkbon wordt aangemaakt, doe X." Zapier regelt de aanleiding en de leidingen.

Slecht voor: grote hoeveelheden historische gegevens ophalen, of alles met veel volume. Zapier rekent per taak af en dat loopt snel op.

Voor e-Boekhouden en Exact Online: kijk in stap 2 van `discovery.md` of ze op Zapier staan en of de acties die de ondernemer nodig heeft (bijvoorbeeld openstaande posten of facturen lezen) erbij zitten. Neem dat niet aan; meld wat je vond.

**Noem de kosten hardop.** Een ondernemer die een onverwachte maandrekening van Zapier ontdekt, geeft de koppeling de schuld, en daar heeft hij gelijk in.

```
Dit loopt via Zapier. Bij jouw volume zijn het ongeveer 40 taken per dag; kijk
op de prijspagina van Zapier welk abonnement daarbij hoort en wat dat nu kost.
Prima als het dat waard is, maar goed om te weten voordat we bouwen.
```

Noem geen bedrag voor een abonnement van Zapier uit je geheugen; prijzen veranderen. Lees de actuele prijs of laat de ondernemer hem bekijken.

---

## 3. Vaste export

**Wanneer:** niet in de lijst en niet op Zapier, maar het systeem kan op vaste momenten een bestand mailen of klaarzetten. Voor Nederlandse boekhoudpakketten zonder eigen koppeling (e-Boekhouden, Exact Online) is een export van bijvoorbeeld openstaande posten, grootboekmutaties of de btw-rubrieken vaak de eenvoudigste en betrouwbaarste route.

**Onderschat.** Geen tokens die verlopen, geen limieten, geen API-wijzigingen. Voor een dagelijkse behoefte is het vaak gewoon beter dan een live koppeling.

Inrichten:

1. Stel de export in het bronsysteem in: dagelijks (of wekelijks), naar een vast adres of een vaste map
2. Houd die inbox of map in de gaten voor het bestand
3. Lees het in en gebruik het

De grootste zwakte is vertraging. Een dagelijkse export kan niets ondersteunen wat gegevens van hetzelfde uur nodig heeft. Zeg dat, in plaats van het de ondernemer zelf te laten ontdekken.

**Het faalt stil.** Komt de export niet meer binnen, dan geeft niets een fout: de gegevens raken gewoon verouderd. Bouw een controle in: is er langer dan de verwachte tussenpoos geen bestand binnengekomen, zeg dat dan duidelijk.

---

## 4. Noodoplossing op schermniveau

**Wanneer:** al het andere is mislukt en de behoefte is echt.

Van nature kwetsbaar. Hij gaat stuk zodra de leverancier zijn scherm verandert, en dat gebeurt zonder waarschuwing.

Alleen gepast als:

- De gegevens echt niet op een andere manier te bereiken zijn
- De behoefte groot genoeg is om het onderhoud te rechtvaardigen
- De ondernemer begrijpt dat het stukgaat, en ongeveer hoe vaak

Zeg het gewoon:

```
Dit zou werken, maar het hangt met plakband aan elkaar: elke wijziging in hun
scherm breekt het, en je merkt het pas als de gegevens wegblijven.

Voordat we daaraan beginnen: kun je dit één keer per week met de hand
exporteren? Minder slim, maar het werkt volgend jaar nog.
```

De handmatige export aanraden boven de kwetsbare automatisering is meestal de juiste keuze, en ondernemers waarderen het dat je dat zegt.

---

## Kiezen als er meer werken

| Voorrang | Redenering |
|---|---|
| Minste bewegende delen | Elk onderdeel kan zonder toezicht stukgaan |
| Niets te onderhouden | De ondernemer kan het niet repareren en gaat er niemand voor betalen |
| Faalt luid | Stil falen is erger dan geen koppeling |
| Alleen lezen waar het kan | Smallere toegang, kleinere gevolgen |
| Geen kosten per taak | Tenzij de ondernemer ermee heeft ingestemd |

**Een dagelijkse CSV die altijd werkt, wint van een live API die elk kwartaal stukgaat.** Wat de ondernemer echt eist, is dat zijn ochtendoverzicht klopt, niet dat de koppeling elegant is.

---

## De bouw afbakenen

Welke route ook: bouw alleen wat is afgebakend.

```
Fout:  Koppel e-Boekhouden.
Goed:  Zet elke maandag een export van de openstaande debiteuren uit
       e-Boekhouden in de map "Exports", zodat invoice-chase ermee kan werken.
```

De tweede is vanmiddag te bouwen en te toetsen tegen een bekend antwoord. De eerste is een project zonder definitie van klaar.

Meer gegevensstromen komen erbij als iets ze nodig heeft. Het hele API-oppervlak vooraf bouwen betekent code beveiligen en onderhouden die niets gebruikt.
