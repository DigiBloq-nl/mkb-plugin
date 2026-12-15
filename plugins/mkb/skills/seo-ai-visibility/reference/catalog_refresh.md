> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Catalogus opfrissen

De grote productronde voor webwinkels. Scoor elk product, herschrijf de slechtste, voer door in goedgekeurde porties.

Shopify en Wix zijn de gekoppelde routes. Wix biedt een volledige lees- en schrijf-API voor de site, dus een grote opfrisronde van catalogus en site wordt daar rechtstreeks doorgevoerd, net als bij Shopify; het scoren, de volgorde op omzet en de goedkeuringsmomenten per portie hieronder zijn bij beide gelijk.

Zonder een van beide werk je vanuit een CSV-export van de producten en geef je een gecorrigeerde CSV terug om te importeren; ook dan zijn het scoren en herschrijven gelijk.

---

## Wat gescoord wordt

Vier velden per product, elk goed of fout met een reden.

| Veld | Goed als |
|---|---|
| Titel | Zegt in gewone woorden wat het product is. Geen kale SKU, geen stapel zoekwoorden. Onder ongeveer 70 tekens |
| Omschrijving | Beantwoordt wat het is, waar het op past, wat erbij zit en wat het anders maakt. Minstens een paar echte zinnen |
| Alt-tekst van afbeeldingen | Aanwezig bij elke afbeelding en beschrijft de afbeelding. Niet de producttitel erin gekopieerd |
| SEO-titel en -omschrijving | Aanwezig, uniek, binnen de lengtegrenzen, anders dan de producttitel |

Een vijfde controle die de moeite waard is: **dubbele omschrijvingen**. Winkels hebben vaak dezelfde alinea bij veertig producten. Markeer de groepen.

---

## De scoreronde

Draai eerst over de hele catalogus, voordat je iets schrijft. De ondernemer moet zien hoe groot het probleem is.

```
Cataloguscontrole: 412 producten

SEO-omschrijving ontbreekt          318   77%
Alt-tekst ontbreekt of dubbel       287   70%
Omschrijving onder 40 woorden       201   49%
Dubbele omschrijvingstekst           94   23%  (11 groepen)
Titel is een kale SKU                38    9%

Volledig compleet                    41   10%

Slechtste 25 op omzet: 19 hebben geen SEO-velden en 22 geen alt-tekst. Die
kosten geld, dus die gaan eerst.
```

**Sorteer op omzet, niet op score.** Een product verbeteren dat één keer per jaar verkocht wordt, verspilt de goedkeuringsaandacht van de ondernemer. Sorteer op verkochte aantallen of omzet over de laatste 90 dagen en begin bovenaan. Zeg dat je dit doet.

---

## Herschrijven

Lees [het gedeelde stemprofiel](../../../shared/voice-profile.md). Producttekst draagt de stem van de winkel net zo goed als mail.

**Titels.** Wat het is, dan het onderscheidende detail. Merk, model, maat en materiaal waar die voor een koper tellen.

```
Fout:  HVAC-FLT-2025-B
Fout:  Beste Premium Topkwaliteit Luchtfilter Cv Airco Ventilatie F7 Goedkoop
Goed:  ePM1-plissefilter voor ventilatie-unit, 20x25x1 cm, 6 stuks
```

**Omschrijvingen.** De eerste zin zegt wat het is en voor wie. Dan de specifieke gegevens: afmetingen, waar het op past, wat er in de doos zit, hoe lang het meegaat. Dan alles wat echt onderscheidend is.

```
Geplisseerd filter voor ventilatie-units met een filtervak van 20x25x1 cm.
Vangt stuifmeel, stof, huidschilfers van huisdieren en fijne deeltjes, de
klasse die veel mensen met allergie zoeken. Zes filters, ongeveer een jaar
lang als je ze elke twee maanden vervangt. Meet je huidige filter voordat
je bestelt.
```

(Filterklasse, afmetingen en vervangtermijn in dit voorbeeld zijn illustratief; in een echte omschrijving komen ze uit de productgegevens of van de ondernemer.)

**Alt-tekst.** Beschrijf de afbeelding, voor iemand die haar niet kan zien. Dit is in de eerste plaats toegankelijkheid en pas daarna een voordeel voor zoekmachines.

```
Fout:  filter online kopen beste prijs
Goed:  Wit geplisseerd filter, vooraanzicht, met de maat 20x25x1 cm
       gedrukt op de kartonnen rand
```

**Verzin nooit productgegevens.** Afmetingen, materialen, waar het op past, keurmerken en land van herkomst komen uit de bestaande productgegevens of van de ondernemer. Ontbreken ze, schrijf er dan omheen en meld het ("lijst met passende modellen nodig voor 14 producten") in plaats van te gokken. Een verkeerde bewering over waar iets op past, levert retouren op.

---

## Goedkeuring per portie

**Porties van 20 tot 25. Elke portie krijgt haar eigen ja.** Een herschrijfpatroon dat er bij drie voorbeelden goed uitzag en bij 400 producten fout is, is een heel lange middag terugdraaien.

Laat vóór de eerste portie drie volledige voorbeelden van voor en na zien en zorg dat jullie het eens zijn over het patroon. De aanpak bijstellen op drie producten kost niets.

```
Portie 3 van 17: producten 51 t/m 75, gerangschikt op omzet over 90 dagen

Wijzigt:   25 titels, 25 omschrijvingen, 61 alt-teksten, 25 SEO-omschrijvingen
Voorbeeld: <3 volledige paren van voor en na>
Raakt niet aan: prijzen, voorraad, varianten, collecties, publicatiestatus
Terug te draaien: Ja, oorspronkelijke waarden bewaard in catalogus-backup-2026-07-27.csv

Deze 25 doorvoeren?
```

Regels die dit veilig houden:

- **Bewaar de originelen vóór de eerste schrijfactie.** Een CSV met de huidige waarden, altijd, zonder uitzondering.
- **Kom nooit aan prijs, voorraad, varianten of publicatiestatus.** Deze skill wijzigt hoe producten beschreven worden. Verder niets.
- **Stop bij de eerste verrassing.** Geeft een schrijfactie een fout of komt een veld anders terug dan wat is verstuurd, stop dan de run en meld het in plaats van door te gaan met de overige porties.
- **Meld per portie.** Doorgevoerd, overgeslagen, mislukt, met productnamen.

---

## Gestructureerde gegevens voor producten

Zijn de omschrijvingen schoon, voeg dan `Product`-schema met `Offer` toe. De meeste winkelplatforms maken dat zelf aan; kijk wat er al is voordat je een tweede, tegenstrijdig blok toevoegt.

Markeer alleen wat waar en zichtbaar is: prijs (in `EUR`, voor consumenten inclusief btw), beschikbaarheid, merk, SKU, en scores die van echte reviews op de pagina komen.

---

## Zonder Shopify of Wix

Vraag om de productexport (de meeste platforms hebben er een) en geef een gecorrigeerd bestand terug om te importeren.

Zeg de route gewoon: "Exporteer je producten naar CSV, stuur me het bestand, dan stuur ik een versie terug met herschreven titels, omschrijvingen, alt-teksten en SEO-velden. Jij importeert hem en controleert de eerste paar voordat je hem helemaal laat lopen."

Zelfde scoren, zelfde volgorde op omzet, zelfde porties bij het controleren. Het enige verschil is dat de ondernemer op importeren klikt.
