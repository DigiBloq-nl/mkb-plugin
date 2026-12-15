> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# De aanbiedingsbrief naar DocuSign sturen

Alleen fase 6, en alleen als de ondernemer in fase 1 voor DocuSign koos.

Gebruikt Claude in Chrome om de DocuSign-omgeving te bedienen, zodat de ondernemer niets
met de hand in DocuSign hoeft te doen.

---

## De harde regel

**De envelop wordt als concept opgeslagen en nooit verstuurd.** Fase 6 gaat niet verder
dan "Opslaan als concept" zonder dat de ondernemer uitdrukkelijk bevestigt dat die de
envelop heeft bekeken en hem verstuurd wil hebben. Een aanbiedingsbrief die een kandidaat
bereikt voordat de ondernemer hem las, is niet terug te halen.

---

## Waarom de browser en niet de API

De DocuSign-API neemt een document alleen aan uit een sjabloon dat al in het account
staat, of vanaf een URL die hij zonder inloggegevens kan ophalen. Een bestandsupload
accepteert hij niet. Een aanbiedingsbrief noemt een persoon en diens salaris; hem op een
openbaar bereikbaar adres zetten om de koppeling tevreden te stellen, is onder geen
enkele omstandigheid een optie.

De browserroute omzeilt dat: het bestand wordt geüpload vanuit de eigen, ingelogde sessie
van de ondernemer, en er wordt nooit iets gepubliceerd. Daarom is deze fase geschreven als
route door de schermen.

---

## Vóór je de browser opent

Zorg dat je de volledige naam en het mailadres van de kandidaat hebt. Vraag ze in fase 1
of aan het eind van fase 5, nooit midden in de browserroute (`gotchas.md`, punt 2).

---

## Browserroute

1. Ga naar `https://app.docusign.com`. De ondernemer is normaal al ingelogd. Verschijnt
   een inlogscherm, wacht dan en vraag de ondernemer in te loggen; ga daarna verder.
2. Klik op **Start** en daarna op **Send an Envelope**. Afhankelijk van de versie en
   taalinstelling heet dit **New** of **Use a Template**, of staat het er in het Nederlands.
3. **Upload de aanbiedingsbrief.** Klik op "Upload Documents" en upload het bestand
   `[Functie]-Aanbiedingsbrief.docx` uit fase 5.
4. **Voeg de ondertekenaar toe.** Voeg bij Recipients de kandidaat toe als ondertekenaar
   met rol "Signer", met de naam en het mailadres die je al hebt.
5. **Voeg de afzender toe als CC** als de ondernemer een kopie wil. Vraag het bij twijfel.
6. **Zet het onderwerp:** `Aanbod: [Functienaam] bij [Bedrijfsnaam]`
7. **Voeg een bericht toe.** Twee hartelijke regels aan de kandidaat bij de voornaam:
   blij om het aanbod te doen, lees en teken wanneer het uitkomt, vragen zijn welkom.
8. **Plaats de handtekeningvelden.** Zet op het document een veld Signature en een veld
   Date Signed op de aanvaardingsregel onderaan de brief.
9. **Opslaan als concept.** Niet versturen.

Geef daarna de link naar het concept en vraag de ondernemer de plaats van de handtekening
te controleren en hier te bevestigen wanneer die klaar is om te versturen.

---

## Terugvalroute

Is DocuSign niet beschikbaar of mislukt de browserroute bij een stap, schrijf dan via de
gekoppelde mailkoppeling (Gmail, of Microsoft 365 via `build-connector`) een conceptmail
met de aanbiedingsbrief als bijlage en een notitie om hem met de hand in DocuSign te
uploaden.

**Laat het concept zien voordat je het verstuurt.** De terugvalroute verlaagt de lat voor
goedkeuring niet; het is hetzelfde moment, langs een andere weg.

Werkt geen van beide, dan is de `.docx` op schijf een volledige uitkomst. Zeg dat het
versturen niet is gebeurd en geef het bestand.
