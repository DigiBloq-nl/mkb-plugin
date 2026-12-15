> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen

Gewone fouten en randgevallen bij de maandafsluiting. Elke valkuil heeft het
patroon, de reden waarom het ertoe doet, en een voorbeeld van fout en goed.

*(Namen en bedragen hieronder zijn fictief.)*

---

## Valkuil: gesplitste transacties als dubbel melden

**Waarom het ertoe doet:** één aankoop die over meerdere grootboekrekeningen is
verdeeld, verschijnt in een export als meerdere regels: zelfde leverancier,
zelfde datum, verschillende bedragen. Die als dubbel melden stuurt de
ondernemer op een zinloze zoektocht.

### Fout

> Gemeld als dubbel: Kantoorvakhandel Noord € 47,50 op 12 maart en
> Kantoorvakhandel Noord € 62,50 op 12 maart, zelfde leverancier, zelfde
> datum.

Beide regels hebben hetzelfde transactie-ID: het zijn delen van één aankoop van
€ 110 over "Kantoorartikelen" en "Inventaris".

### Goed

Groepeer regels op het transactie- of boekingsnummer van het pakket voordat je
dubbele zoekt. Vergelijk alleen transacties met verschillende nummers. Delen
van dezelfde transactie zijn nooit dubbel. In Xero is een splitsing één
document met `line_item_cardinality` groter dan 1: vergelijk documenten, nooit
regels.

---

## Valkuil: in bankregels zoeken naar dubbele in een pakket met documenten

**Waarom het ertoe doet:** een inkoopfactuur die twee keer is ingevoerd (in
Xero, Moneybird, Digibloq of een ander pakket met documenten) staat als twee
onbetaalde documenten en levert geen bankregel op tot er een wordt betaald. Een
zoektocht in de bank meldt de administratie als schoon, terwijl de dubbele
wacht om twee keer te worden betaald.

### Fout

> 212 bankmutaties van de maand doorzocht. Geen dubbele paren gevonden.

De dubbele zit in de inkoopfacturen, niet in de bankmutaties.

### Goed

Zoek in inkoop- en verkoopfacturen: zelfde contact, zelfde totaal, binnen 5
dagen, beide onbetaald of een al betaald binnen de periode (het geval
"één keer betaald, staat op het punt twee keer betaald te worden" is het dure).
Zeg waarop is gezocht ("inkoop- en verkoopfacturen, geen bankregels"), zodat
de ondernemer weet wat de schone uitkomst dekt. Uitwerking voor Xero in
[xero-reconcile.md](xero-reconcile.md).

---

## Valkuil: een terugbetaling als ontbrekende uitbetaling zien

**Waarom het ertoe doet:** een terugbetaling via PayPal verschijnt als
negatieve transactie in het uitbetalingsrapport. Behandel je die als niet
gekoppelde uitgave, dan meld je een terechte terugbetaling als probleem.

### Fout

> Gemeld: PayPal-uitgave van −€ 89,00 op 18 maart heeft geen bijbehorende
> bijschrijving in de administratie. Mogelijk ontbrekende transactie.

De −€ 89,00 is een terugbetaling aan een klant. Die hoort bij een creditnota,
niet bij een bijschrijving.

### Goed

Scheid ontvangsten (positief) en uitgaven (negatief) voordat je aansluit.
Vergelijk negatieve bedragen van de provider met creditnota's of
terugbetalingen in de administratie, niet met bijschrijvingen. Meld een
negatief bedrag alleen als er geen creditnota bestaat.

---

## Valkuil: het bruto PayPal-bedrag vergelijken met de netto bijschrijving

**Waarom het ertoe doet:** de administratie boekt vaak de netto storting op de
bank (na de kosten van PayPal), maar het transactierapport van PayPal toont het
bruto verkoopbedrag. Bruto met netto vergelijken geeft altijd een verschil ter
grootte van de kosten.

### Fout

> Verschil: PayPal-uitbetaling € 500,00, bijschrijving € 484,80, verschil
> € 15,20. Gemeld als aansluitfout.

De € 15,20 zijn de transactiekosten van PayPal. Dat is verwacht en klopt.

### Goed

Gebruik de **netto uitbetaling** uit het PayPal-rapport
(`transaction_info.transaction_amount.value` min
`transaction_info.fee_amount.value`) bij de vergelijking met de bijschrijving
op de bank. Is het verschil na correctie voor de kosten kleiner dan € 0,50,
markeer het dan als AANGESLOTEN.

---

## Valkuil: voorbij stap 6 gaan met niet opgeloste meldingen

**Waarom het ertoe doet:** het afsluitpakket is het eindstuk dat de ondernemer
bewaart of deelt met de boekhouder of accountant. Wie het maakt met open
meldingen, bakt fouten in het archief.

### Fout

> De ondernemer heeft nog niet gereageerd op de 3 niet gecategoriseerde
> transacties. Ik maak het pakket nu alvast, dan heeft hij iets om naar te
> kijken.

### Goed

Wacht bij stap 6 tot de ondernemer elke melding heeft erkend: opgelost ("boek
dit op kantoorartikelen") of uitdrukkelijk uitgesteld ("zet die op 'later
bekijken'"). Pas dan maak je het pakket. Uitgestelde posten staan op het
tabblad Acties en worden niet stilletjes weggelaten.

---

## Valkuil: een btw-tijdvak dat in deze maand eindigt negeren

**Waarom het ertoe doet:** eindigt het btw-tijdvak met deze maand (bij
kwartaalaangifte maart, juni, september en december), dan zijn niet
gecategoriseerde posten, inkoopfacturen zonder btw-bedrag en verkopen zonder
tarief niet alleen een rommeltje in de boeken, maar ook een fout in de
aangifte.

### Fout

> Maand afgesloten. 6 posten op "Nog te verdelen" uitgesteld naar later.

### Goed

Zeg dat het tijdvak met deze maand eindigt en dat de uitgestelde posten de
btw-aangifte raken. Bied `/tax-prep` aan als volgende stap
(`../../../shared/nl-fiscaal-kader.md`). Reken de btw niet zelf uit.
