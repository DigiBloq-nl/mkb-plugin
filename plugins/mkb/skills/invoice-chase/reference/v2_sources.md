> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Meer bronnen

Meer facturen in beeld. Dezelfde toon, dezelfde goedkeuringsmomenten.

---

## Bronnen voor debiteuren

Boekhoudpakketten zijn gelijkwaardig
(`../../../shared/connector-neutrality.md`): wat er gekoppeld is, is de bron
voor de debiteuren. Zijn er twee gekoppeld, vraag dan in welk pakket de
facturen staan en noem het.

| Bron | Toelichting |
|---|---|
| Digibloq | Openstaande verkoopfacturen per relatie, met factuurdatum en vervaldatum, voor zover de koppeling ze aanbiedt. Neem toolnamen over uit de toollijst van de gekoppelde server (`../../../shared/connector-call-shapes.md`) |
| e-Boekhouden | Geen koppeling in deze plugin: een CSV-export van de openstaande posten, of `build-connector` |
| Exact Online | Geen koppeling in deze plugin: een export van de openstaande posten, of `build-connector` |
| Moneybird | Openstaande verkoopfacturen per contact, voor zover de koppeling ze aanbiedt. Neem toolnamen over uit de toollijst van de gekoppelde server. Of Moneybird zelf een herinnering kan versturen, hangt af van wat de koppeling biedt; anders gaat de herinnering via de mailkoppeling of als tekst terug |
| Xero | Openstaande debiteuren per contact (`get_aged_receivables`) met factuurdetails |
| Zoho Books | `list_invoices` met `status=overdue` (sorteer op `due_date`): elke regel heeft `due_days`, `balance`, `customer_name`, `email`, `reminders_sent`, `last_reminder_sent_date` en de online `invoice_url` voor in de herinnering. `list_contacts` met `filter_by=Invoice.OverDue` geeft het totaal per klant. Geen tool om een herinnering te versturen: herinneringen gaan via de mailkoppeling of komen terug als tekst |
| PayPal | Facturen en het moment van uitbetaling |
| Stripe | Vervallen facturen en mislukte abonnementsbetalingen. Haal ze op als het gekoppeld is |

**Haal op uit elke gekoppelde bron en ontdubbel daarna.** Dezelfde factuur kan
zowel in het boekhoudpakket als bij de betaalprovider staan. Vergelijk op klant
plus bedrag plus datum en geef de voorkeur aan de versie uit het
boekhoudpakket: dat is wat de boeken van de ondernemer zeggen.

**Een export geeft vaak het saldo en niet de persoon.** Een CSV met
openstaande posten bevat soms alleen klantnamen en bedragen, zonder
e-mailadres of telefoonnummer. Koppel elke naam dan aan een contact in Gmail
of het CRM voordat je iets opstelt, en zeg het bij naam als er geen match is
("drie klanten op de lijst hebben geen e-mailadres") in plaats van ze
stilletjes uit de run te laten vallen.

---

## De controle op betalingen in de laatste 14 dagen

Deze controle draait bij elke gekoppelde betaalprovider, niet alleen bij
PayPal.

Een klant die vrijdag via Stripe betaalde en maandag een herinnering krijgt
op basis van het boekhoudpakket, is de schadelijkste fout van deze skill. Het
is gênant, het oogt slordig, en het treft juist de klanten die netjes betalen.

Controleer uitbetalingen in PayPal, Stripe en Shopify voordat je iets
opstelt. Toont een ervan een recente betaling, markeer dan "mogelijk betaald,
controleren" in plaats van een concept te maken.

Periode: 14 dagen voor elke bron behalve PayPal, dat over 7 dagen wordt
opgevraagd (3 bij een nieuwe poging na een snelheidslimiet), omdat een bredere
periode de 429-fouten veroorzaakt. Zeg in de samenvatting als PayPal op de
korte periode draaide.

Betalingen via Mollie, Airwallex of rechtstreeks op de bank (overboeking,
iDEAL) hebben geen koppeling in deze plugin. Zie je ze niet in het
boekhoudpakket (omdat de bank daar nog niet is ingelezen), vraag dan om een
export of bied `build-connector` aan, en zeg in de samenvatting dat ze niet
zijn gecontroleerd.

Sleutel voor de vergelijking: het e-mailadres als zowel het boekhoudpakket als
de betaalprovider of webshop er een geeft; anders de naam, in de tabel
gemarkeerd met "alleen op naam gematcht, controleren". Het klantrecord bij een
betaalprovider en dat in een boekhoudpakket verschillen voor dezelfde persoon
vaak in schrijfwijze; het e-mailadres is de stabiele sleutel.

---

## Versturen

| Route | Wanneer |
|---|---|
| PayPal | De factuur komt uit PayPal. Verstuurt direct, met goedkeuring |
| Stripe | De eigen herinnering van Stripe, met goedkeuring |
| Gmail | Al het andere: zet een echt concept klaar in de mailbox van de ondernemer |
| Outlook of Microsoft 365 | Via `build-connector`; tot die koppeling er is, als tekst om te plakken |
| Alleen concept | Geen mailkoppeling. Opgemaakte tekst om te plakken |

Een concept in het echte mailprogramma van de ondernemer is een duidelijke
verbetering ten opzichte van losse tekst. Het komt in de conceptenmap waar hij
al werkt, en de geschiedenis van het gesprek blijft heel.

---

## Stem

Herinneringen gaan uit onder de naam van de ondernemer. Lees
[het gedeelde stemprofiel](../../../shared/voice-profile.md) voordat je iets
opstelt.

Er spelen twee aparte dingen, en allebei tellen:

- `tone-matching.md` bepaalt **hoe stellig** het bericht is, op basis van het
  betaalgedrag
- Het stemprofiel bepaalt **hoe het klinkt**

Een herinnering die precies stellig genoeg is maar niet klinkt als de
ondernemer, wordt alsnog met de hand herschreven, en dat is precies wat deze
skill moet voorkomen.

---

## Wat niet verandert

- Niets gaat weg zonder uitdrukkelijke goedkeuring, één reeks tegelijk
- Geen herinnering aan iemand die niet in een overzicht van debiteuren staat.
  Nooit uit het geheugen
- Goede betalers krijgen een vriendelijke mail, wie vaak te laat betaalt een
  stellige, en de score verandert niet
- Zonder koppeling werkt het nog steeds: een CSV met debiteuren erin,
  opgestelde herinneringen eruit
- Bij consumenten is de 14-dagenbrief een aparte stap, nooit een gewone
  herinnering met kosten erin
