> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Onderzoek van de website

Lees dit voordat je de site van de ondernemer ophaalt. Het doel is vragen
vervangen die de site al beantwoordt, niet een onderzoeksfase bovenop het
gesprek: de start moet nog steeds binnen 15 tot 20 minuten klaar zijn.

---

## Wat je ophaalt

De homepage, plus wat hiervan bestaat en vanaf de homepage gelinkt is: over
ons, diensten of producten, prijzen, vestigingen, contact. Drie of vier
pagina's in totaal is genoeg; dit is geen volledige crawl van de site.

## Wat je eruit haalt

| Gegeven | Waar het voor dient |
|---|---|
| Wat ze echt verkopen | Bedrijfscontext; scherper dan alleen een omschrijving van één zin door de ondernemer |
| Aan wie ze verkopen (consumenten, bedrijven, beide; een specifieke niche) | Elke skill die tekst voor klanten schrijft |
| Werkgebied of vestigingen | Skills voor lokale dienstverlening en winkels |
| Signalen over de teamgrootte (teamfoto's, "ons team", aantal vestigingen) | Controle op het antwoord uit het gesprek, nooit een vervanging ervan |
| Prijspositie (premium, budget, middensegment: afgeleid, niet als bedrag geraden) | Skills voor offertes en marketing |
| De woorden die ze voor hun eigen werk gebruiken | Voedt `shared/voice-profile.md` direct: dit is echte tekst van de ondernemer zelf, nog voordat er een mail is gelezen |
| Huisstijlkleuren (overheersende achtergrond- en accentkleur uit de eigen CSS van de site) | De welkomstpagina en elke pagina daarna, volgens `shared/artifact-style.md` |
| Een opgegeven lettertype (font-family), als dat makkelijk te vinden is | Idem; alleen toegepast als het via Google Fonts te laden is, anders overslaan, nooit tegen de CSP vechten |

**Leid niets af wat de site niet echt zegt.** "Ziet er premium uit" op basis van
een foto is een gok; "prijzen vanaf € 200" op een prijzenpagina is een feit.
Houd die twee gescheiden in wat je terugvertelt: zeg het als iets is afgeleid
in plaats van gelezen.

KvK-nummer, btw-identificatienummer en adres die op de site staan, mag je
voorlezen ter bevestiging, maar bewaar ze alleen als de ondernemer ze
bevestigt. Neem ze nooit over van een andere site of uit je geheugen.

---

## Laten zien wat je vond

Laat het altijd zien voordat je iets bewaart, en houd het kort: een muur van
gevonden feiten is erger dan het gesprek dat hij moest vervangen.

```
Ik heb je site gelezen. Het lijkt erop: onderhoud en reparatie van
installaties voor bedrijven, regio Utrecht, en service op dezelfde dag is
belangrijk voor je: het staat op elke pagina. In je huisstijl zie ik een
donkergroen en een schreefletter.

Klopt er iets niet, of zal ik dat ook voor je rapporten gebruiken?
```

**Zie een correctie als normaal, niet als mislukking.** Sites raken
verouderd, en dat een ondernemer in tien seconden één fout detail ziet, is
precies waarom je het concept laat zien in plaats van het stil te bewaren.

---

## Huisstijlwaarden ophalen

Haal de twee of drie kleuren die echt terugkomen op de site (meestal te zien in
een kop, een knop of de achtergrond van een logo) en een lettertype dat in de
eigen stylesheet van de pagina staat. Bedenk geen palet uit één foto; haal
alleen op wat structureel in de eigen CSS of in herhaalde opmaak van de site
zit.

**Pas het alleen toe na een "ja".** Laat de vondst zien in hetzelfde bericht
als de samenvatting van het bedrijf (zie hierboven), en zet de kleuren en het
lettertype alleen in de waarden van de welkomstpagina
(`shared/artifact-style.md`) als de ondernemer het bevestigt. Is het
lettertype van de site niet via Google Fonts te laden, houd dan stil de
standaard van de huisstijl aan; toon nooit een kapot lettertype alsof het
werkt.

Bewaar de uitgewerkte waarden, niet de ruwe gegevens van de site, in de velden
Brand colors en Logo van het blok `## Business context` (opmaak in
[onboard-checklist.md](onboard-checklist.md)), zodat de pagina van elke latere
skill dezelfde afgewerkte waarden leest zonder ze opnieuw af te leiden.

---

## Als er geen website is, of de ondernemer slaat het over

Zeg niet dat er iets verloren gaat; ga direct naar het gesprek. Deze stap is
een kortere weg als hij er is, nooit een vereiste:

```
Geen probleem. Dan stel ik je gewoon een paar vragen.
```
