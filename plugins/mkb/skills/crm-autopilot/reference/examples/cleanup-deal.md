> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Voorbeeld: een verouderde deal opschonen (fictief)

Uitgewerkt scenario voor de route opschonen: de gebruiker vraagt de skill één bepaalde deal te controleren, de skill toont de bevindingen en wacht op goedkeuring.

## Uitgangssituatie

- Deal: "Lindeboom uitbreiding Q2", fase "Offerte verstuurd", bedrag € 18.000, sluitdatum 15-05, volgende stap "prijs sturen", `notes_last_updated` 22 dagen geleden
- Aan de deal zijn twee contacten gekoppeld: Sanne Visser en Bram Rietveld
- In de mail van de afgelopen 14 dagen met Sanne zit een thread van 18-04 met het onderwerp "Re: prijzen Lindeboom", waarin Sanne de prijs bevestigde en zei "we tekenen zodra onze juridische check klaar is, waarschijnlijk half juni"
- Een agenda-afspraak op 20-04 met de titel "Lindeboom: doorloop juridische check" had een nieuwe deelnemer, `maria.chen@lindeboom.example`, die niet in HubSpot en niet bij de deal staat
- Geen mail, afspraak of notitie wijst erop dat de deal van fase veranderd is

## De gebruiker zegt

> "Ruim de deal Lindeboom uitbreiding Q2 op."

## Wat de skill doet

**Stap 1: bedoeling bepalen.**
Route opschonen, beperkt tot één genoemde deal.

**Stap 2: context verzamelen.**
Haalt het dealrecord op. Haalt mailthreads van de afgelopen 14 dagen met Sanne en Bram op. Haalt agenda-afspraken uit dezelfde periode op.

**Stap 3: zoeken.**
De deal is uitdrukkelijk genoemd; niets op te zoeken. Contacten in recente mails en afspraken: Sanne (bij de deal), Bram (bij de deal), Maria Chen (niet bij de deal, niet in HubSpot).

**Stap 4: de controlelijst aflopen.**

De skill schrijft nog NIETS. Hij maakt deze lijst om te beoordelen:

> **Opschonen: Lindeboom uitbreiding Q2**
>
> **1. Datum laatste activiteit.** De deal toont 22 dagen oud. Nieuwere activiteit gevonden: mail van Sanne van 18-04 ("Re: prijzen Lindeboom"), afspraak van 20-04 ("Lindeboom: doorloop juridische check"). Geen van beide is in HubSpot vastgelegd.
> **→ Voorstel:** de mail van 18-04 en de afspraak van 20-04 vastleggen als activiteiten op deze deal.
>
> **2. Veld volgende stap.** Nu "prijs sturen". De mail van 18-04 laat zien dat de prijs verstuurd en door Sanne bevestigd is.
> **→ Voorstel:** `hs_next_step`: "prijs sturen" → "wachten op akkoord juridische check".
>
> **3. Dealfase.** Nu "Offerte verstuurd". Geen bewijs van een fasewijziging: Sanne zei dat ze *na* de juridische check tekenen. De fase klopt met de werkelijkheid.
> **→ Alleen markeren, geen wijziging.**
>
> **4. Sluitdatum.** Nu 15-05. De mail van Sanne van 18-04 zegt "waarschijnlijk half juni".
> **→ Voorstel:** `closedate`: 15-05 → 15-06.
>
> **5. Bedrag.** Nu € 18.000. De mail van 18-04 bevestigt 50 licenties à € 360 = € 18.000. Geen wijziging nodig.
> **→ Geen actie.**
>
> **6. Gekoppelde contacten.** Maria Chen (`maria.chen@lindeboom.example`) was bij de afspraak over de juridische check op 20-04. Niet bij de deal, niet in HubSpot.
> **→ Voorstel:** het contact aanmaken en aan de deal koppelen.
>
> **7. Notities op orde.** Geen tegenstrijdige notities gevonden in de afgelopen 90 dagen.
> **→ Geen actie.**
>
> Punten 1, 2, 4 en 6 goedkeuren om te schrijven? Of noem welke.

**Stap 5: goedkeuringsmoment.**
Wacht op de gebruiker. De gebruiker antwoordt: *"Ja op alles behalve 4. Laat de sluitdatum staan, ze is misschien te optimistisch."*

**Stap 6: goedgekeurde punten uitvoeren.**
- Legt de mail van 18-04 vast als mailactiviteit
- Legt de afspraak van 20-04 vast als gespreksactiviteit met deelnemers Sanne, Bram en (net aangemaakt) Maria
- Werkt `hs_next_step` bij naar "wachten op akkoord juridische check"
- Werkt `closedate` NIET bij
- Maakt het contact Maria Chen aan en koppelt het aan de deal

**Rapport.**

> Wijzigingen geschreven in Lindeboom uitbreiding Q2:
> - Mail van 18-04 en gesprek van 20-04 vastgelegd als activiteiten
> - Volgende stap bijgewerkt naar "wachten op akkoord juridische check"
> - Contact Maria Chen (maria.chen@lindeboom.example) aangemaakt en aan de deal toegevoegd
> Sluitdatum ongewijzigd, zoals je wilde.
> De dealfase is gemarkeerd als in overeenstemming met de werkelijkheid; geen wijziging nodig.
> [HubSpot: Lindeboom uitbreiding Q2]

## Wat dit voorbeeld laat zien

- Elke veldcontrole uit `../cleanup-checklist.md` toegepast op één deal
- Huidig → voorstel naast elkaar bij elke voorgestelde wijziging
- Fasewijziging terecht alleen gemarkeerd
- De gebruiker keurt een selectie goed, en de skill volgt die selectie precies
- Het aanmaken van een contact zit in dezelfde goedkeuringsronde
