> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Gegevensbronnen

Waar de getallen vandaan komen, hoe je ze zonder koppeling krijgt en hoe je de twee verhalen die ze vertellen met elkaar aansluit.

---

## Koppelingen

| Bron | Status | Wat je ophaalt |
|---|---|---|
| Canva | Beschikbaar | Beeldmateriaal maken vanuit een geschreven briefing |
| Meta (Facebook, Instagram), Google Ads, TikTok Ads | Geen eigen koppeling in deze plugin; bereikbaar via een Zapier-koppeling die met `build-connector` is gebouwd, één keer aangeboden als de ondernemer daar adverteert | Wat de gekoppelde Zapier-acties beschikbaar maken. Zonder koppeling werkt de CSV-export |
| HubSpot | Optioneel, maar veel waarde | Leads per bron, gewonnen deals per bron: de toets op de claims van het platform |
| Digibloq, Moneybird, Shopify, Stripe (Exact Online via `build-connector`, e-Boekhouden via CSV) | Optioneel | Omzet die in de periode werkelijk is ontvangen |

**Controleer voordat je iets aanneemt.** Mislukt een Zapier-actie, probeer het dan niet in een lus opnieuw en blijf niet hangen. Zeg dat de route niet beschikbaar is, schakel over op de export en ga door. Benader nooit rechtstreeks een platform zonder koppeling: het loopt via een gebouwde Zapier-koppeling of een CSV.

---

## Het CSV-exportpad

Dit is de gewone route. Behandel haar als standaard, niet als noodoplossing.

### Wat je vraagt, in de woorden van de ondernemer

- **Google Ads:** "Ga in Google Ads naar Campagnes, zet de periode op de laatste 30 dagen, klik op het downloadpictogram en kies CSV."
- **Meta (Facebook en Instagram):** "Advertentiebeheer, tabblad Campagnes, Rapporten, Exporteren, laatste 30 dagen."
- **TikTok:** "Ads Manager, tabblad Campagne, Exporteren, laatste 30 dagen."

De menunamen verschillen per taalinstelling en veranderen soms; noem ze als richting, niet als garantie.

Vraag ook om 90 dagen als de vraag over de trend gaat en niet over deze maand. Zeg waarom: "30 dagen laat zien waar we staan, 90 laat zien welke kant het op gaat."

### Het bestand lezen

Kolomnamen verschillen per platform, per taalinstelling en per exportinstelling. Koppel ze, neem niets aan.

| Wat je nodig hebt | Gangbare kolomnamen |
|---|---|
| Uitgaven | `Amount spent (EUR)`, `Besteed bedrag (EUR)`, `Cost`, `Kosten`, `Total spent` |
| Vertoningen | `Impressions`, `Impr.`, `Weergaven` |
| Klikken | `Clicks (all)`, `Link clicks`, `Clicks`, `Klikken`, `Linkklikken` |
| Resultaten | `Results`, `Resultaten`, `Conversions`, `Conversies`, `Leads`, `Purchases`, `Aankopen` |
| Kosten per resultaat | `Cost per result`, `Kosten per resultaat`, `Cost / conv.`, of zelf berekenen |
| Bereik en frequentie | `Reach`, `Bereik`, `Frequency`, `Frequentie` |
| Periode | Meestal in een kopregel boven de tabel, niet als kolom |

**Twee valkuilen in echte exports.** Ten eerste kan `Results` per campagne iets anders betekenen: bij de ene rij is het resultaat een leadformulier, bij de andere een paginaweergave. Kijk naar de kolom `Result type` als die er is; is die er niet, zeg dan dat de resultaten tussen campagnes niet vergelijkbaar zijn in plaats van ze op te tellen. Ten tweede komen valutatekens en scheidingstekens als tekst binnen, en een Nederlandse export gebruikt een komma voor decimalen en een punt voor duizendtallen. Haal ze weg en lees de notatie goed voordat je rekent.

Ontbreekt een kolom die je nodig hebt, noem hem dan: "Deze export heeft uitgaven en klikken maar geen conversiekolom, dus ik kan je vertellen wat het verkeer kostte en niets over wat het opleverde." Bied daarna de exportinstelling aan die hem wel meeneemt.

---

## Platformcijfers aansluiten op het CRM

Ze zullen nooit gelijk zijn. Het verschil is informatie, geen fout.

**Waarom platforms meer melden:**

- Conversies na alleen bekijken: iemand zag de advertentie, klikte niet, kocht later
- Toeschrijving over apparaten heen die het CRM niet kan zien
- Toeschrijvingsvensters, vaak 7 dagen na een klik en 1 dag na een weergave
- Elk platform claimt dezelfde conversie als een klant meerdere advertenties heeft gezien

**Waarom het CRM minder meldt:**

- Het bronveld is leeg bij records die met de hand zijn aangemaakt
- Telefoontjes en mensen die langskomen hebben helemaal geen digitale bron
- Ingevulde formulieren die nooit een CRM-record zijn geworden

### De methode

1. Haal de door het platform gemelde resultaten per campagne op
2. Haal CRM-leads en gewonnen deals met die bron op, over dezelfde periode
3. Toon beide naast elkaar, met wie ze meldde
4. Geef de ondernemer één getal om op te sturen (kosten per binnengehaalde opdracht uit het CRM) en benoem het platformcijfer als de optimistische bovengrens

### Meld het zo

```
Betaalde social: Voorjaarsonderhoud
  Uitgaven                   € 1.840
  Platform zegt              34 conversies, € 54 per stuk
  CRM zegt                   19 leads eraan gekoppeld, 6 werden een opdracht
  Kosten per echte opdracht  € 307
  Het verschil               Het platform telt mensen die de advertentie zagen
                             en later belden. Het CRM telt alleen wat gelabeld is.
                             Het echte getal ligt waarschijnlijk ertussen,
                             dichter bij het CRM.
```

Publiceer nooit één gemengd cijfer. Ondernemers sturen deze getallen door naar compagnons en financiers.

---

## Als er helemaal geen meting is

Veel kleine accounts draaien advertenties zonder pixel en zonder conversiegebeurtenis. Klikken zijn dan het enige signaal.

Zeg het eerlijk: "Er is geen conversiemeting op dit account, dus niemand (ik niet en het platform niet) kan je vertellen wat deze advertenties hebben opgeleverd. We kunnen de kosten per klik tussen campagnes vergelijken. Dat zegt welke creatie aandacht trok, en verder niets."

Bied de oplossing daarna als eerste advies aan, vóór elke budgetwijziging. Eerst meten, dan bijsturen; anders rust elk later advies op niets.
