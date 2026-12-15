> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Voorbeeld: een gesprek vastleggen met een ontbrekend contact (fictief)

Uitgewerkt scenario voor de route gesprek: de agenda-afspraak heeft drie deelnemers, en een van hen staat nog niet in HubSpot.

## Uitgangssituatie

- De gebruiker heeft net een Google Meet van 30 minuten afgerond met de titel "Lindeboom: technische verdieping", om 10:00
- Deelnemers in de agenda-uitnodiging: de gebruiker, `sanne.visser@lindeboom.example`, `bram.rietveld@lindeboom.example`
- Sanne Visser is een bestaand HubSpot-contact bij de deal "Lindeboom uitbreiding Q2"
- Bram Rietveld staat NIET in HubSpot
- Lindeboom uitbreiding Q2 is de enige open deal van Sanne

## De gebruiker zegt

> "Leg dit gesprek vast."

## Wat de skill doet

**Stap 1: bedoeling bepalen.**
Route gesprek. Er is geen afspraak genoemd, dus de skill valt terug op de meest recente afgeronde afspraak van de afgelopen 24 uur.

**Stap 2: context verzamelen.**
Vindt de afspraak "Lindeboom: technische verdieping" van 10:00. Laat de gebruiker bevestigen voordat hij verdergaat:

> *"Ik leg het gesprek 'Lindeboom: technische verdieping' van vanochtend 10:00 vast. Klopt dat?"*

De gebruiker bevestigt.

Leest de gegevens van de afspraak: 30 minuten, externe deelnemers `sanne.visser@lindeboom.example` en `bram.rietveld@lindeboom.example`. Geen beschrijving bij de afspraak.

**Stap 3: contact en deal vinden.**
- Zoekt `sanne.visser@lindeboom.example` → bestaat (Sanne Visser, bij Lindeboom uitbreiding Q2).
- Zoekt `bram.rietveld@lindeboom.example` → bestaat niet.
- Kondigt het aanmaken van het contact aan:

> *"Bram Rietveld (bram.rietveld@lindeboom.example) staat niet in HubSpot. Ik maak het contact aan en koppel het aan de deal Lindeboom uitbreiding Q2."*

Maakt het contact aan met `email`, `firstname: Bram`, `lastname: Rietveld`, `company: Lindeboom` (afgeleid uit het maildomein). Koppelt het aan de deal.

Deal zoeken: de enige open deal van Sanne is Lindeboom uitbreiding Q2; ondubbelzinnig.

**Stap 4: uitvoeren.**
Schrijft een gespreksactiviteit op Lindeboom uitbreiding Q2:
- `hs_call_title`: Lindeboom: technische verdieping
- `hs_call_body`: "Gesprek gehouden; notities volgen." (Geen beschrijving bij de afspraak; de tijdelijke tekst wordt aan de gebruiker gemeld, zodat hij weet dat hij details kan toevoegen.)
- `hs_call_duration`: 30 min
- `hs_timestamp`: vandaag 10:00
- Gekoppelde contacten: Sanne Visser, Bram Rietveld
- Gekoppelde deal: Lindeboom uitbreiding Q2

**Stap 5: goedkeuringsmoment.**
Het aanmaken van het contact is aangekondigd voor het schrijven. Het schrijven van de activiteit gebeurt direct, omdat de gebruiker uitdrukkelijk vroeg "leg dit gesprek vast".

**Stap 6: rapporteren.**

> Gespreksactiviteit vastgelegd bij Lindeboom uitbreiding Q2:
> *"Lindeboom: technische verdieping" (30 min, 10:00)*
> Nieuw contact aangemaakt: Bram Rietveld (bram.rietveld@lindeboom.example), gekoppeld aan de deal.
> De tekst van het gesprek is tijdelijk; vul je notities aan als je ze op de tijdlijn van de deal wilt.
> [HubSpot: Lindeboom uitbreiding Q2]

## Wat dit voorbeeld laat zien

- Terugvallen op de meest recente afspraak als de gebruiker geen afspraak noemt
- Bevestigen voordat je handelt op afgeleide context
- Een contact aanmaken met het bedrijf afgeleid uit het maildomein
- Een tijdelijke tekst met melding aan de gebruiker als er geen notities zijn
- Meerdere contacten (bestaand en net aangemaakt) aan dezelfde activiteit koppelen
