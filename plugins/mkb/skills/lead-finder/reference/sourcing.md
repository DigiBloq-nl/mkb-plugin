> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Vergelijkbare bedrijven vinden

Twee routes. Apollo of Clay als die gekoppeld zijn, onderzoek op internet als dat niet zo is. Beide leveren een echte lijst op.

---

## Met Apollo

De hoofdroute. Filter op de dimensies van het profiel en haal in dezelfde ronde contacten en signalen op.

Bruikbare filters, ruwweg op volgorde van waarde voor dit segment:

- Branche en subbranche
- Klasse van het aantal medewerkers
- Straal rond de vestiging van de ondernemer
- Gebruikte technologie, als die iets zegt over de fit
- Recente vacatures
- Investering of wisseling van eigenaar

Zoek contacten op functie, niet op naam. Bij mkb-doelgroepen zijn de functies van beslissers die het zoeken waard zijn: eigenaar, directeur, DGA, bedrijfsleider, hoofd bedrijfsvoering, facilitair manager (en de Engelse varianten als owner, managing director, operations manager). Functienamen verschillen enorm per branche: kijk hoe de bestaande contacten van de ondernemer heten en zoek daarop. De Nederlandse dekking van internationale databronnen is wisselend; zeg het als een zoekopdracht weinig oplevert.

**Clay** is gelijkwaardig aan Apollo (`../../../shared/connector-neutrality.md`): de gekoppelde tool voert de zoekopdracht uit. Zelfde aanpak, andere tool: `find-and-enrich-company` voor de vergelijkbare bedrijven, `find-and-enrich-contacts-at-company` voor de mensen. Beide kosten credits; noem de geschatte credits voordat je zoekt.

---

## Zonder Apollo: onderzoek op internet

Langzamer, kleiner, en per rij vaak beter omdat er naar elk bedrijf echt gekeken is. Behandel dit niet als mindere uitvoer.

### Algemene bronnen

- **KvK-handelsregister**: zoeken op naam, plaats en activiteit (SBI-code) geeft rechtsvorm, vestigingen en of het bedrijf nog bestaat. Grotere selecties zijn betaalde producten van de KvK `[te controleren]`.
- Ledenlijsten van brancheverenigingen: meestal de beste losse bron
- Ondernemersverenigingen en bedrijvenkringen in de regio
- Reviewplatforms (Google, Kiyoh, Trustpilot), gefilterd op categorie en regio
- Bedrijfspagina's op LinkedIn (bekijken, niet automatisch schrapen)
- Regionaal nieuws over uitbreiding, opening en prijzen
- Vacaturesites (werk.nl, Indeed, LinkedIn) voor groei als signaal

### Per branche

| Branche | Waar de lijst staat |
|---|---|
| Vakmensen en bouw | Bekendmakingen van omgevingsvergunningen (gemeente, officielebekendmakingen.nl), erkenningsregisters, ledenlijsten van brancheorganisaties |
| Zorg | Openbare registers van zorgaanbieders en beroepsbeoefenaars, lijsten van beroepsverenigingen |
| Horeca en winkels | Google Maps, bezorgplatforms, winkelcentrum- en binnenstadsoverzichten, ledenlijsten van horeca- en winkeliersverenigingen |
| Zakelijke dienstverlening | Zoekregisters van beroepsorganisaties (advocaten, accountants), winnaars van brancheprijzen |
| Productie | Leveranciersgidsen, exposantenlijsten van vakbeurzen, brancheregisters |
| Goede doelen en stichtingen | ANBI-register van de Belastingdienst, overzichten van fondsen |
| Vastgoedbeheer | Bedrijfsvastgoedsites, ledenlijsten van vastgoedorganisaties, Kadaster (betaald) |
| Overheid en semi-overheid | Gunningen en aankondigingen op TenderNed |

**Bekendmakingen van vergunningen zijn voor vakmensen de meest onderschatte bron.** Ze zijn openbaar, hebben een datum, en een aanvraag is zelf al een koopsignaal.

### Contactpersonen vinden zonder databron

- De team- en over-ons-pagina's op de website van het bedrijf
- Het KvK-handelsregister (bestuurders en eigenaren)
- Ledenlijsten van verenigingen, vaak met een contactpersoon
- Reacties op reviews, vaak ondertekend door de eigenaar

Neem alleen zakelijke contactgegevens over, met de bron erbij (AVG). Kun je geen contact vinden, houd het bedrijf en markeer het contact als onbekend. Schrap geen goed passend bedrijf omdat de naam ontbreekt; misschien kent de ondernemer ze al.

---

## Hoeveel rijen

Mik op 40 tot 60 bedrijven.

Een geschraapte lijst van vijfhonderd rijen ziet er indrukwekkend uit en wordt genegeerd, omdat de ondernemer niet kan zien met welke twintig hij moet beginnen, en dat uitzoeken meer moeite kost dan het oorspronkelijke handwerk. Veertig onderzochte rijen met elk een reden worden wel afgewerkt.

Is het profiel echt smal en bestaan er maar 12 bedrijven, lever er dan 12 en zeg dat. Een korte, eerlijke lijst is prima. Aanvullen met slecht passende bedrijven om een aantal te halen, maakt de rangschikking kapot, en die is de hele waarde van het resultaat.

---

## Controle

Bevestig voordat een rij op de lijst komt dat het bedrijf nog bestaat en nog past. Lijsten verouderen, bedrijven sluiten, en een lijst met opgeheven bedrijven wordt na de derde mislukte poging weggelegd.

Controleer of de website werkt en het bedrijf actief lijkt, en kijk in het KvK-handelsregister of het niet is uitgeschreven. Dat is snel, en het is het verschil tussen een lijst die wordt afgewerkt en een die wordt weggegooid.
