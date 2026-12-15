> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Toon afstemmen

Rekenregels voor de score en richtlijnen voor de toon van de mails in
invoice-chase.

## Score

Geef elke klant een score op basis van het betaalgedrag in het boekhoudpakket
over de laatste 12 maanden. Er zijn minimaal 3 facturen nodig voor een score;
met minder dan 3 wordt het `occasionally-late`.

| Score | Criterium |
|---|---|
| `good-payer` | Op tijd of eerder betaald bij 75% of meer van de facturen |
| `occasionally-late` | Te laat betaald bij 25% tot en met 50% van de facturen, of minder dan 3 facturen bekend |
| `repeat-late` | Te laat betaald bij meer dan 50% van de facturen |

"Op tijd" betekent dat de betaling op of vóór de vervaldatum van de factuur is
ontvangen.

## Toon per score

| Score | Toon | Karakter |
|---|---|---|
| `good-payer` | Vriendelijk | Hartelijk, gaat uit van een vergissing. Begint welwillend. |
| `occasionally-late` | Neutraal | Zakelijk, zonder oordeel. Feitelijke opvolging. |
| `repeat-late` | Stellig | Direct, noemt een uiterste datum. Niet warm, niet beschuldigend. |

## Onderwerpregels

- Vriendelijk: `Herinnering: factuur [N] van € [bedrag]`
- Neutraal: `Opvolging: factuur [N] van € [bedrag] is vervallen`
- Stellig: `Betalingsachterstand: factuur [N] van € [bedrag] ([X] dagen over de vervaldatum)`

## Opbouw van de tekst (elke toon)

Elke herinnering bevat: factuurnummer(s), totaal openstaand bedrag, de
oorspronkelijke vervaldatum, het aantal dagen te laat, en een betaallink of
de betaalgegevens (IBAN van de ondernemer en het factuurnummer als kenmerk,
uit het boekhoudpakket, nooit verzonnen).

Aanvullingen per toon:
- **Vriendelijk**: één zin begrip ("Het kan druk zijn, dat snap ik")
- **Neutraal**: geen, alleen feiten
- **Stellig**: één zin met een uiterste datum ("Wil je het bedrag uiterlijk
  [datum] overmaken?")

Eén oproep tot actie per mail. Nooit twee.

## De 14-dagenbrief (consumenten)

Is de klant een consument en wil de ondernemer buitengerechtelijke
incassokosten kunnen rekenen, dan is een gewone herinnering niet genoeg: eerst
moet een aanmaning met een betaaltermijn van 14 dagen worden verstuurd, met
daarin wat er gebeurt als er niet wordt betaald (de 14-dagenbrief, Wet
incassokosten). Regels voor de skill:

- Stel de 14-dagenbrief alleen voor bij een consument, en alleen als aparte
  stap die de ondernemer bewust kiest.
- Neem de verplichte inhoud en de hoogte van de incassokosten niet uit je
  geheugen. Verwijs naar `../../../shared/nl-fiscaal-kader.md` en neem de
  markering `[te controleren]` over. Vul geen bedrag aan incassokosten in dat
  de ondernemer niet zelf heeft gecontroleerd.
- Noem in de brief geen uiterste datum die je zelf hebt uitgerekend. Wanneer
  de termijn van 14 dagen precies begint te lopen, laat je de ondernemer
  vaststellen `[te controleren]`.
- Bij bedrijven is geen 14-dagenbrief nodig; daar gelden de afspraken uit de
  overeenkomst of de algemene voorwaarden. Verwijs daarnaar en citeer ze
  letterlijk, of laat het weg.

## Regel voor samenvoegen

Heeft een klant meerdere vervallen facturen, voeg ze dan samen in één mail.
Noem elke factuur (nummer, bedrag, vervaldatum) en daarna het totaal. Gebruik
de score van de klant, niet die van de oudste factuur.
