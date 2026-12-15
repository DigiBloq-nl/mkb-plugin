> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Auditchecklist

Alles wat je bij een crawl controleert, en hoe je rangschikt wat eruit komt.

Dit werkt op elke openbare website zonder koppeling. Haal de pagina's op, lees de HTML en leg vast wat er staat.

---

## Wat je ophaalt

| Doel | Waarom |
|---|---|
| Homepage | Titels, belangrijkste beweringen, gestructureerde gegevens, navigatie |
| Elke dienst- of categoriepagina | De pagina's die gevonden moeten worden op wat klanten zoeken |
| Locatiepagina's | Lokaal zoeken hangt ervan af dat deze bestaan en van elkaar verschillen |
| Contact en over ons | Waar openingstijden, adres, werkgebied en erkenningen staan |
| Blog of kennisbank, recente stukken | Of de content actueel is en echte vragen beantwoordt |
| `/robots.txt` | Regels voor crawlers, ook AI-crawlers |
| `/sitemap.xml` | Of pagina's überhaupt te ontdekken zijn |
| `/llms.txt` | Meestal afwezig; dat is een bevinding |

Noem alles wat onbereikbaar is. Een 404 op een pagina die vanuit het hoofdmenu gelinkt is, is op zich een bevinding.

---

## Technische controles

| Controle | Goed ziet eruit als |
|---|---|
| Robots-regels | Geen algemene disallow die zoek- of AI-crawlers per ongeluk blokkeert |
| Sitemap | Aanwezig, actueel, met echte URL's, genoemd in robots.txt |
| HTTPS | Hele site, geen gemengde inhoud |
| Zichtbaar zonder JavaScript | Hoofdinhoud aanwezig in het kale HTML-antwoord |
| Canonical-tags | Eén per pagina, die naar zichzelf wijst tenzij er bewust wordt samengevoegd |
| Weergave op mobiel | Leesbaar en aan te tikken op telefoonbreedte |
| Laadsnelheid | Hoofdinhoud binnen een paar seconden zichtbaar op een normale verbinding |
| Kapotte links | Geen in de hoofdnavigatie of op de pagina's die omzet brengen |
| Dubbele inhoud | Niet dezelfde alinea op tien locatiepagina's met alleen de plaatsnaam anders |

---

## Controles op de pagina, per pagina

| Controle | Goed ziet eruit als |
|---|---|
| Title-tag | Aanwezig, uniek, onder ongeveer 60 tekens, zegt wat de pagina is |
| Meta-omschrijving | Aanwezig, uniek, onder ongeveer 155 tekens, leest alsof een mens hem schreef |
| H1 | Precies één, passend bij waar de pagina over gaat |
| Kopvolgorde | H2's en H3's logisch genest, niet gekozen op hoe ze eruitzien |
| Alt-tekst van afbeeldingen | Beschrijft de afbeelding, geen lijst zoekwoorden |
| Interne links | Pagina's die omzet brengen zijn in twee klikken vanaf de homepage te bereiken |
| Aantal woorden | Genoeg om de vraag te beantwoorden. Geen streefgetal: dunne inhoud is een symptoom, niet de ziekte |
| Contactgegevens | Overal dezelfde naam, hetzelfde adres en telefoonnummer |
| Bedrijfsgegevens | KvK-nummer en, waar het hoort, btw-identificatienummer op de site, zoals de ondernemer ze opgaf; nooit zelf invullen |

---

## Controles op inhoud

- Geeft elke pagina antwoord op een vraag die een klant echt zou typen of hardop zou stellen?
- Staan de feiten die een klant nodig heeft (prijsindicatie, werkgebied, openingstijden, wat erbij zit) gewoon in de tekst, of zitten ze verstopt in marketingtaal?
- Wordt iets elders op de site tegengesproken? Twee verschillende telefoonnummers komt vaak voor en kost veel.
- Is iets verouderd? Prijzen, medewerkers, werkgebieden, het jaartal in de copyrightregel.
- Is er een pagina voor elke echte dienst, of één pagina die alles opsomt?

---

## Controles buiten de site

| Bron | Waarom het telt |
|---|---|
| Google Bedrijfsprofiel | Geclaimd, volledig, openingstijden juist, categorieën goed |
| Branchegidsen | Vakspecifieke vermeldingen die assistenten en zoekmachines allebei lezen |
| Reviewplatforms (Google, Kiyoh, Trustpilot en andere) | Aanwezigheid en actualiteit, niet alleen het aantal sterren |
| Lokale vermeldingen | Naam, adres en telefoonnummer precies gelijk aan de site |
| Handelsregister van de KvK | Handelsnaam en vestigingsadres gelijk aan wat de site zegt |

Verschillende gegevens tussen vermeldingen zijn een van de meest voorkomende oorzaken dat een bedrijf door zoekmachines en assistenten verkeerd wordt beschreven.

---

## Scoren

Scoor elke bevinding op twee assen. Rangschik eerst op effect.

| Effect | Betekenis |
|---|---|
| Hoog | Blokkeert vindbaarheid helemaal, of zegt iets onjuists over het bedrijf |
| Middel | Vermindert hoe goed een pagina presteert of hoe juist ze begrepen wordt |
| Laag | Echte verbetering, geen haast |

| Inspanning | Betekenis |
|---|---|
| Klein | Eén bestand, één veld, minder dan een uur |
| Middel | Een pagina herschrijven of een reeks aanpassingen |
| Groot | Structureel: nieuwe pagina's, een sjabloonwijziging, een ontwikkelaar |

De gebruikelijke volgorde, die voor de meeste kleine sites klopt:

1. Crawlers deblokkeren die per ongeluk zijn uitgesloten: hoog effect, kleine inspanning
2. Inhoud herstellen die alleen met JavaScript zichtbaar is: hoog effect, wisselend
3. Foute of tegenstrijdige feiten corrigeren: hoog effect, kleine inspanning
4. Schema.org-gegevens toevoegen: hoog effect, kleine inspanning
5. llms.txt publiceren: middel effect, kleine inspanning
6. Bedrijfsvermeldingen claimen en aanvullen: hoog effect, middel inspanning
7. Titels en meta-omschrijvingen verbeteren: middel effect, kleine inspanning
8. Dunne of niets beantwoordende inhoud herschrijven: hoog effect, grote inspanning

---

## De audit rapporteren

Vijf bevindingen in de hoofdtekst. Al het andere in een bijlage.

```
Okonkwo Installatietechniek (fictief): audit zoekmachines en AI-zichtbaarheid
Gecrawld 27-07-2026 · 14 pagina's · okonkwo-installatie.example

De versie in één regel: de site leest prima voor mensen, maar AI-crawlers worden
geblokkeerd door een regel in robots.txt en er zijn nergens gestructureerde
gegevens, dus assistenten kunnen basisfeiten over het bedrijf niet bevestigen.

Verbeter deze vijf, in deze volgorde:

1. robots.txt blokkeert GPTBot en ClaudeBot       Hoog effect · 10 minuten
2. Geen schema.org-opmaak op welke pagina ook     Hoog effect · 1 uur
3. Werkgebied zegt "heel Midden-Nederland", geen plaatsen   Hoog effect · 30 minuten
4. Openingstijden in Google Bedrijfsprofiel kloppen niet    Hoog effect · 15 minuten
5. Geen llms.txt                                   Middel effect · 20 minuten

Nog negen bevindingen in de bijlage, geen ervan dringend.

Wat ik niet kon controleren: het klantenportaal op /account zit achter een inlog.
```

**Geen totaalscore.** Eén getal nodigt uit tot vergelijking met een getal van een concurrent dat niet bestaat, en verbergt welke verbetering telt.
