> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# DocuSign: contracten ophalen om na te kijken

Gebruik de DocuSign-koppeling om enveloppen op te halen die op ondertekening wachten.

## Openstaande enveloppen ophalen

Gebruik `getEnvelopes` om enveloppen met status `sent` of `delivered` op te halen (wachten op actie van de ontvanger):

```
Tool: getEnvelopes
Params: { status: "sent" }  // of "delivered"
```

Je krijgt een lijst enveloppen met: `envelopeId`, `emailSubject`, `createdDateTime`, `status`, `recipients`.

## Document uit een envelop halen

Gebruik `getEnvelope` met het `envelopeId` voor de volledige gegevens van de envelop en download daarna het document om het te lezen.

## Wat je niet doet

- Roep nooit `triggerWorkflow` aan of een andere actie die de envelop verder in het ondertekenproces brengt.
- Roep nooit `updateEnvelope` aan om het document te wijzigen.
- Roep nooit `createEnvelope` aan: deze skill kijkt alleen na.

## Terugvalroute

Is DocuSign niet gekoppeld of wordt de envelop niet gevonden:

```
"DocuSign is niet gekoppeld. Plak de tekst van het contract of voeg het bestand toe."
```
