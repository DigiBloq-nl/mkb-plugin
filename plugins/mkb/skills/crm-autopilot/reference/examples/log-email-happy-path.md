> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Voorbeeld: mail vastleggen bij een bestaande deal (zonder problemen, fictief)

Een uitgewerkt scenario voor de route mail: het contact bestaat, de deal is ondubbelzinnig, de activiteit wordt netjes vastgelegd.

## Uitgangssituatie

- De gebruiker bekijkt een mailthread met het onderwerp "Opvolging prijzen Lindeboom Q2"
- De thread heeft drie berichten tussen de gebruiker en `sanne.visser@lindeboom.example` in de afgelopen twee dagen
- `sanne.visser@lindeboom.example` is een bestaand contact in HubSpot
- Ze is gekoppeld aan precies één open deal: "Lindeboom uitbreiding Q2" (offerte verstuurd, € 18.000, sluitdatum 15-05)

## De gebruiker zegt

> "Zet deze thread bij de deal."

## Wat de skill doet

**Stap 1: bedoeling bepalen.**
Route mail (de gebruiker zei "deze thread").

**Stap 2: context verzamelen.**
Leest de thread. Onderwerp: "Opvolging prijzen Lindeboom Q2". Laatste bericht (gisteren 16:12) van Sanne: *"Akkoord, 50 licenties à € 360 per licentie is prima. De getekende opdrachtbevestiging stuur ik vrijdag."* Belangrijkste externe contact: `sanne.visser@lindeboom.example`.

**Stap 3: contact en deal vinden.**
Zoekt `sanne.visser@lindeboom.example` → contact bestaat (Sanne Visser, Lindeboom Software B.V.). Vindt de open deals die aan haar gekoppeld zijn: precies één, "Lindeboom uitbreiding Q2". Ondubbelzinnig.

**Stap 4: uitvoeren.**
Schrijft een mailactiviteit op Lindeboom uitbreiding Q2:
- `hs_email_subject`: Opvolging prijzen Lindeboom Q2
- `hs_email_text`: "Sanne bevestigde 50 licenties à € 360 per licentie (€ 18.000). Getekende opdrachtbevestiging komt vrijdag."
- `hs_timestamp`: gisteren 16:12
- Gekoppeld contact: Sanne Visser
- Gekoppelde deal: Lindeboom uitbreiding Q2

**Stap 5: goedkeuringsmoment.**
Het contact bestond al, dus geen aankondiging van aanmaken nodig. Het schrijven van de activiteit gebeurt direct; geen apart goedkeuringsmoment, omdat de gebruiker er uitdrukkelijk om vroeg.

**Stap 6: rapporteren.**

> Mailactiviteit vastgelegd bij Lindeboom uitbreiding Q2:
> *"Sanne bevestigde 50 licenties à € 360 per licentie (€ 18.000). Getekende opdrachtbevestiging komt vrijdag."*
> Tijdstip gisteren 16:12. Geen contact aangemaakt; Sanne stond al bij de deal.
> [HubSpot: Lindeboom uitbreiding Q2]

## Waarom dit het pad zonder problemen is

- Eén ondubbelzinnige deal; geen vage overeenkomst nodig
- Het contact bestond al; geen route voor aanmaken
- Het onderwerp van de thread is beschrijvend; bruikbaar als titel van de activiteit
- De samenvatting richt zich op beslissingen en getallen, niet op de volledige thread
