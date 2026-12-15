> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Gegevensbronnen

Welke koppeling welk deel van de puls beantwoordt. Haal alles in één parallelle ronde op.

---

## HubSpot: de trechter

De ruggengraat van deze skill. Zonder HubSpot is de trechterconversie niet beschikbaar en leunt de puls op de omzetlijn.

| Weergave | Wat je ophaalt |
|---|---|
| Trechterconversie | Deals per fase, met aanmaak- en sluitdatum |
| Aantal leads | Contacten aangemaakt in de periode, met de broneigenschap |
| Verdeling naar bron | Contacten gegroepeerd op oorspronkelijke bron |
| Winratio | Gewonnen deals gedeeld door afgesloten deals (gewonnen plus verloren) |
| Doorlooptijd | Mediaan aantal dagen van aanmaken tot sluiten, alleen gewonnen deals |
| Vastgelopen deals | Deals zonder activiteit in 14 dagen of meer, of met een sluitdatum in het verleden die nog openstaan |
| Reactiesnelheid | Tijd van het aanmaken van het contact tot de eerste geregistreerde activiteit |

**Pas op met dealwaarde.** Dat is een verwachting, geen omzet. Presenteer een gewogen pijplijn nooit als verdiend geld.

**Uitweg:** een CSV-export van de deals uit het CRM geeft dezelfde trechterweergaven.

---

## Omzetbronnen

| Bron | Het best voor |
|---|---|
| Boekhoudpakket (Digibloq, Moneybird, Xero, Zoho Books; Exact Online via `build-connector`, e-Boekhouden via export) | Gefactureerde omzet: het getal dat aansluit op de administratie |
| Stripe, PayPal | Moment van uitbetaling, kosten, terugbetalingen, abonnementsomzet |
| Shopify | Aantal bestellingen, omzet per SKU, percentage herhaalaankopen |

**Kies per puls één omzetbron en zeg welke.** Is een boekhoudpakket gekoppeld, dan wint dat: betaaldiensten en webwinkels leveren dan alleen de verdeling naar kanaal en product. Optellen over bronnen heen telt dubbel, soms meer dan dubbel.

**Voorkom daarna dubbeltellen binnen die ene bron.** Een omzetoverzicht per klant kan voor dezelfde klant een samenvattingsregel en een aparte totaalregel geven, bijvoorbeeld als er subklanten of projecten zijn. Beide hebben hetzelfde bedrag. Filter regels die als totaal zijn gemarkeerd voordat je klanten rangschikt of de concentratie berekent; anders neemt één klant twee plekken in de ranglijst in en is het concentratiecijfer te hoog. Zie ook `../../../shared/boekhoudpakket-valkuilen.md`.

**Btw.** Gebruik omzet exclusief btw. Geeft een bron bedragen inclusief btw (veel betaaldiensten en webwinkels doen dat), zeg dat dan en vergelijk geen bedragen inclusief met bedragen exclusief.

---

## Advertentieplatforms

| Bron | Wat je ophaalt |
|---|---|
| Meta, Google Ads, TikTok Ads | Geen eigen koppeling in deze plugin. Is er een Zapier-koppeling die met `build-connector` is gebouwd, haal dan op campagneniveau de laatste 7 dagen en de 7 dagen daarvoor op: uitgaven, vertoningen, klikken, resultaten, kosten per resultaat. Zonder koppeling: vraag om een CSV-export. Dezelfde lezing en valkuilen als `ad-manager` (`../../ad-manager/SKILL.md`); lees die vóór de eerste aanroep |

**Eerlijk over toeschrijving.** Advertentieplatforms melden conversies die ze claimen. Het CRM meldt leads die het ontving. Die zijn het zelden eens, en het verschil is geen fout. Meld beide en benoem het verschil, in plaats van het vleiende getal te kiezen.

---

## Nieuwsbriefprogramma: mail als kanaal

Mailchimp, Laposta en vergelijkbare programma's hebben geen eigen koppeling in deze plugin. Ze komen binnen via `build-connector` of via een export uit het programma.

| Weergave | Wat je ophaalt |
|---|---|
| Campagnerendement | Resultaten per campagne met omzettoeschrijving: openingen, klikken en toegeschreven omzet per campagne |
| Kanaallijn | Webwinkelresultaten, voor het deel van de omzet dat aan mail is toegeschreven |
| Aantal leads | Groei van het adressenbestand: aanmeldingen en afmeldingen in de periode |

**Dezelfde eerlijkheid over toeschrijving geldt.** De toegeschreven omzet van een nieuwsbriefprogramma is de claim van dat programma, naast de claim van het advertentieplatform en het record in het CRM. Meld haar als het eigen getal van het mailkanaal en benoem het verschil. Vouw haar nooit in één gemengd cijfer.

**Alleen lezen.** Deze skill verstuurt geen mail. Behandel het adressenbestand zelf als niet exporteerbaar, tenzij een aanroep het echt teruggeeft, en neem nooit adressen over in de puls (`../../../shared/personal-data.md`).

**Een inlog- of autorisatiefout is de gezondheid van de koppeling, geen ontbrekende gegevens.** Mislukken aanroepen met een verlopen inlog, dan zegt de regel in de bijlage "nieuwsbriefprogramma: de koppeling moet opnieuw worden geautoriseerd; koppel opnieuw en draai de puls nog eens", niet "geen mailgegevens". Noem de oplossing en ga verder zonder de mailweergaven.

---

## Klantgevoel

| Bron | Wat je ophaalt |
|---|---|
| Openbare reviews | Recente reviews op Google, Kiyoh, Trustpilot en branchesites, via onderzoek op het web |
| PayPal, Stripe | Aantal geschillen en terugboekingen (chargebacks) en de redenen |
| Gmail (Outlook of Microsoft 365 via `build-connector`) | Binnenkomende klachten, opzeggingen, verzoeken om terugbetaling |
| HubSpot | Aantal tickets en thema's, als de klantenservice via het CRM loopt |

Klantgevoel is de voorlopende indicator in deze puls. Het beweegt eerder dan de omzet, en juist daarom hoort het erbij.

---

## De route met geüploade bestanden

Een volwaardige modus, geen noodoplossing. Veel ondernemers in deze groep hebben aan de groeikant helemaal geen nette koppeling.

Wat je vraagt, in gewone taal:

- "Exporteer je deals uit het CRM": trechterconversie
- "Exporteer je omzetrapport over de maand": kanaal- en productresultaten
- "Download de CSV met campagneresultaten uit je advertentieplatform": campagnerendement
- "Plak je recente reviews hier": klantgevoel

Lees de kopregel, koppel de kolommen en bouw precies dezelfde puls. Ontbreekt een kolom die je nodig hebt, noem hem dan ("er is geen bronkolom, dus ik kan de leads niet per kanaal uitsplitsen") in plaats van de weergave stilletjes weg te laten.

---

## Regel voor parallel ophalen

Elke aanroep gaat in één ronde. Deze puls raakt geregeld vijf of zes systemen.

Noteer mislukkingen intern en noem ze één keer in de bijlage. Toon nooit een koppelingsfout midden in de puls: de ondernemer vroeg naar groei, niet naar koppelingen.
