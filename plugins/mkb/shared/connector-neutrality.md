> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Gelijkwaardige koppelingen: regel voor de hele plugin

Geldt voor: **elke skill, elke opdracht, elk referentiebestand en de
startbegeleiding.** Dit is het uitgangspunt van de bron en blijft dat in deze
Nederlandse versie: de pakketten die de ondernemer gebruikt, bepalen wat er
wordt aangeroepen. De plugin bepaalt nooit welk pakket een ondernemer zou
moeten hebben. Dat geldt ook voor Digibloq, het pakket van de makers van deze
versie.

---

## De regel

**Koppelingen in dezelfde categorie zijn gelijkwaardig.** Een boekhoudpakket is
een boekhoudpakket. Een CRM is een CRM. Een mailbox is een mailbox. Geen skill
noemt er een als standaard, als belangrijkste, als degene die voorgaat, als
terugvalpakket, als alternatief of als mindere route. Noem wat gekoppeld is, en
werk daarmee.

Categorieën waarvoor dit geldt, met de koppelingen die de plugin nu meelevert
(alfabetisch, de volgorde die elke lijst in de plugin gebruikt als er meer dan
één wordt genoemd):

| Categorie | Koppelingen in de plugin | Zonder eigen koppeling (via `build-connector` of CSV-export) |
|---|---|---|
| Boekhoudpakket | Moneybird, Xero, Zoho Books | Digibloq (koppeling in voorbereiding), e-Boekhouden, Exact Online |
| CRM | Monday.com, Zoho CRM | HubSpot (eigen koppeling in Claude, waar beschikbaar) |
| Leaddata en verrijking | Apollo, Clay | |
| Mail | Gmail | Microsoft 365 |
| Agenda | Google Calendar | Microsoft 365 |
| Salarisadministratie | geen | Loket, Nmbrs, of een overzicht van de accountant |
| Betalingen | PayPal, Stripe | Mollie, de eigen bank (export van bankmutaties) |
| Webwinkel en kassa (bestellingen en voorraad) | Shopify | |
| Bestanden | Google Drive | Microsoft 365 |
| Klantenservice | Zoho Desk | |

Een pakket dat niet in de middelste kolom staat, wordt bereikt via
`build-connector`, die eerst de officiële koppelingenlijst controleert en
anders via Zapier koppelt, of via een export (CSV, Excel, PDF) die de
ondernemer aanlevert. Is het eenmaal gekoppeld, dan hoort het als
gelijkwaardige koppeling bij zijn categorie. Beloof nooit een directe koppeling
die er niet is.

---

## Wat "gelijkwaardig" in de praktijk betekent

**Toegang gaat per categorie, nooit per pakket.** Een skill die een
boekhoudpakket nodig heeft, zegt "een boekhoudpakket (Digibloq, Moneybird,
Xero of Zoho Books, of een ander via een koppeling of export)", en elk ervan
opent de deur. De koppelingenkaart van de router is op dezelfde manier
geschreven.

**Twee gekoppeld in één categorie: lees beide, tel uit één.** Elke koppeling
levert wat alleen zij heeft. Een getal dat uit één plek moet komen (een
banksaldo, een omzettotaal, het debiteurensaldo) komt uit de bron die de
ondernemer voor die run als leidend aanwijst, en de uitvoer zegt welke. Tel
hetzelfde getal nooit op over twee koppelingen: dan tel je dubbel. De
meerkeuzevraag in stap 5 van de router is hoe de ondernemer de bron aanwijst;
het antwoord geldt voor de sessie en kan in de bedrijfscontext worden
opgeslagen.

**Beperkingen beschrijf je als mogelijkheden, niet als oordeel.** "Deze
koppeling kan geen inkoopfacturen aanmaken, dus de boekingen worden
geëxporteerd om in te voeren" is een mogelijkheid. "Xero is hier alleen-lezen,
beter als je halverwege een overstap zit" is een rangorde. Schrijf de eerste
soort. Waar een koppeling een deel van een skill echt niet kan (een koppeling
met alleen leesrechten kan geen memoriaalboeking maken; Zoho Books heeft geen
inkoopfactuurobject, geen bankkoppeling en geen rapporten via de koppeling),
zeg dan in één regel wat ze niet kan en wat de skill in plaats daarvan doet,
zonder haar te vergelijken met een ander pakket.

**Koppelingen met verbruikskosten noemen de prijs voor ze iets uitgeven.** Een
leaddatakoppeling rekent credits per verrijkte regel. Een skill die er een
gebruikt, noemt het aantal regels en vraagt één keer per run om toestemming
voordat hij verrijkt. Dat is een goedkeuringsmoment, geen rangorde.

**Technische notities per pakket zijn prima.** Een bestand als
`shared/boekhoudpakket-valkuilen.md` beschrijft echt gedrag van koppelingen.
Dat is geen voorkeur; het is een valkuil. Houd die, label ze per koppeling,
en voeg nieuwe toe zodra er valkuilen worden gevonden.

**Uitgewerkte voorbeelden mogen een pakket noemen.** Een voorbeeld moet ergens
op draaien. Moneybird noemen in een voorbeeldgesprek is prima; "laten we eerst
Moneybird koppelen" als advies is dat niet. Voorbeelden laten zien hoe het
pakket van de ondernemer wordt gebruikt, nooit dat er een voor hem wordt
gekozen.

---

## Eén koppeling, twee registraties

Het manifest van de plugin (`.mcp.json`) noemt elke koppeling uit de kaart van
de router, zodat de pluginpagina ze kan tonen. Claude registreert elke
genoemde server onder de naam van de plugin (`mkb:trello`, `mkb:hubspot`) en
voegt die niet altijd samen met hetzelfde product dat de ondernemer al aan zijn
eigen account had gekoppeld. Een ondernemer met Trello kan dus zowel `Trello`
(geautoriseerd) als `mkb:trello` (niet geautoriseerd) zien. Zelfde product,
zelfde server, twee ingangen.

**Het product bepaalt de identiteit, niet de registratie.** `mkb:<naam>` en
`<naam>` zijn één koppeling. Regels, in volgorde:

1. **Roep de ingang aan die geautoriseerd is.** Zijn ze het allebei, gebruik
   dan de eigen ingang van de ondernemer op accountniveau: die heeft al
   toestemming en blijft bestaan als de plugin wordt verwijderd. Roep nooit
   beide aan.
2. **Twee ingangen zijn geen twee koppelingen.** De regel "twee gekoppeld in
   één categorie" hierboven gaat over twee pakketten (twee boekhoudpakketten,
   twee CRM's). Twee registraties van één pakket leiden nooit tot de vraag
   welke bron leidend is.
3. **Een niet-geautoriseerde pluginkopie betekent niet "niet gekoppeld".** Als
   de eigen ingang van de ondernemer werkt, is de koppeling er, punt. Meld haar
   niet als ontbrekend, vraag de ondernemer niet de kopie van de plugin te
   autoriseren, en stuur hem niet naar het tabblad Koppelingen voor een tool
   die al werkt.
4. **Bestaat alleen de pluginkopie en is die niet geautoriseerd,** dan is dat
   de gewone route om te koppelen. Zeg één keer dat de ondernemer hem kan
   autoriseren via het tabblad Koppelingen van de plugin of de koppeling direct
   aan zijn account kan toevoegen; beide werken, geen van beide gaat voor.
5. **Tekst voor de ondernemer noemt het product.** "Trello", nooit
   `mkb:trello`. De regel `Connected tools` in de bedrijfscontext bewaart alleen
   productnamen, zodat een latere skill nooit een registratienaam erft.
6. **Toolnamen hebben een ander voorvoegsel.** Een tool van de plugin heet
   `mcp__plugin_mkb_<server>__<tool>`; die van de ondernemer zelf
   `mcp__<Server>__<tool>`. Alles wat op toolnamen controleert, moet beide
   vormen herkennen.

Wat deze regel niet kan: zorgen dat er maar één ingang zichtbaar is. Dat is
gedrag van het platform. Tot dat verandert, werkt de plugin goed met één
ingang, met twee, en met twee waarvan er één niet geautoriseerd is.

---

## Startbegeleiding en de router

- **Vraag, raad nooit aan.** De startbegeleiding vraagt wat de ondernemer
  gebruikt voor de boekhouding, voor klanten en voor mail. Ze stelt geen pakket
  voor. Heeft de ondernemer niets in een categorie, dan loopt de route zonder
  koppeling en wordt de categorie genoemd ("als je een boekhoudpakket kiest,
  koppel het dan en dit wordt uitgebreider"), zonder productnaam.
- **We hebben het, we koppelen het, of we vallen terug.** In die volgorde,
  één keer gezegd, met de afweging in één regel. Prijs nooit een ander pakket
  aan omdat het onze ontbreekt.
- **De router kiest wat gekoppeld is.** Zijn regels in stap 5 zeggen dat al.
  De gelijkwaardigheidsregel voegt toe: als er in een categorie niets is
  gekoppeld, noemt de router de categorie en de terugvalroute, niet een pakket
  om aan te schaffen.

---

## Wat deze regel niet verandert

- **Goedkeuringsmomenten.** Gelijkwaardig betekent niet toegeeflijk. Elke
  schrijfactie heeft nog steeds een ja nodig.
- **Eerlijkheid over de reikwijdte.** Een skill die voor de Nederlandse
  regels is gebouwd, zegt dat (`shared/currency-and-locale.md`,
  `shared/nl-fiscaal-kader.md`). Dat is een afbakening, geen rangorde van
  pakketten.

---

## Woorden die je vermijdt tussen koppelingen in dezelfde categorie

standaard · belangrijkste · gaat voor · terugval (als label voor een pakket) ·
alternatief · mindere · reserveroute · wat de meeste ondernemers gebruiken ·
aanbevolen · voorkeur

Gebruik in plaats daarvan: "wat gekoppeld is", "het gekoppelde
boekhoudpakket", "een boekhoudpakket (Digibloq, Moneybird, Xero of Zoho
Books)", "de bron die de ondernemer als leidend aanwees".
