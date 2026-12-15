> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Uitgewerkt voorbeeld: Okonkwo Installatietechniek (fictief), juli

Ray Okonkwo heeft Okonkwo Installatietechniek, een installatiebedrijf voor
klimaat en airco met vier monteurs. Canva Pro is gekoppeld. Geen Shopify (hij
is een dienstverlener, geen winkel). HubSpot staat op Starter, dus klaarzetten
van socialmediaberichten is niet beschikbaar en de CSV-route wordt gebruikt.

Het stemprofiel is al gebouwd en staat in `../../../../shared/voice-profile.md`:
korte zinnen, spreektaal, "het werk" en niet "oplossingen", nooit "neem gerust
contact op".

---

## Run 1: de vaste planning

```
Ondernemer: "We zijn stil geworden op Facebook. Kun je zorgen dat we weer posten?"
```

Open de bestaande planning. Die is er nog niet, dus zeg dat en spreek een
ritme af voordat je iets schrijft:

```
Er staat nog niets, dus dit is de eerste planning.

Je hebt vier monteurs en iemand op kantoor, dus drie berichten per week is
haalbaar en twee is comfortabel. Ik zou met twee beginnen en de derde
toevoegen zodra het loopt. Klinkt dat goed?
```

Ray kiest twee per week voor 30 dagen, Facebook en Instagram. Acht berichten,
plus één mail over de verlenging van onderhoudscontracten.

De planning wordt getoond, met de kolom Route die haar werk doet:

| Datum | Kanaal | Route | Thema | Soort beeld | Invalshoek |
|---|---|---|---|---|---|
| 08-07 | Instagram-tijdlijn | Canva (social) | Nuttig | Vierkant bericht | "wat dat ratelende geluid betekent" |
| 08-07 | Facebook | Hergebruik van IG 08-07 | Nuttig | 1200×630 | idem |
| 11-07 | Mail | Alleen tekst | Aanbod | Mailtekst | "je contract loopt op 1 augustus af" |
| 15-07 | Instagram-tijdlijn | Canva (social) | Bewijs | Vierkant bericht | Installatie Kerkstraat, voor en na |
| 18-07 | Instagram-tijdlijn | Canva (social) | Aanbod | Vierkant bericht | "er is nog plek voor onderhoud in juli" |
| 22-07 | Instagram-tijdlijn | Canva (social) | Mensen | Vierkant bericht | Marcus komt het team versterken |
| 25-07 | Instagram-tijdlijn | Canva (social) | Nuttig | Vierkant bericht | "waarom het boven altijd warmer is" |
| 29-07 | Instagram-tijdlijn | Canva (social) | Bewijs | Vierkant bericht | Zakelijk plan voor zes panden |

Zeg de verdeling hardop voordat je verdergaat:

```
Zes regels gaan via Canva. Eén regel hergebruikt het ontwerp van 08-07, dus
die kost geen ontwerpwerk. Eén regel is mail met alleen tekst. Leggen we dit vast?
```

---

## Het ontwerpbudget

```
Ontwerpbudget voor deze reeks:
  Canva-regels:          6
  Kandidaten per regel:  3
  Totaal ontwerpen:      18
  API-aanroepen (ca.):   ~90

De limiet van Canva is 100 verzoeken per minuut. Met één regel per keer en
30 seconden ertussen duurt dit ongeveer 2 minuten. Doorgaan?
```

Ray zegt ja op de standaard. Vastgelegd op 3 voor de sessie.

---

## Inventaris per vak: waar het eerste probleem opdook

Het bewijsbericht van 15-07 gebruikt een voor-en-na-sjabloon met twee
afbeeldingen. Ray stuurde één foto.

```
Het voor-en-na-sjabloon heeft 2 beeldvakken: Before_Image en After_Image.
Je stuurde me één foto (kerkstraat_na.jpg). Hoe vul ik Before_Image?

  1. Je stuurt me de foto van ervoor
  2. Voor dit bericht overstappen op een sjabloon met één afbeelding
```

Hij vindt de foto van ervoor. Beide uploads worden opgevraagd tot ze geslaagd
zijn, beide asset-ID's vastgelegd, en pas dan begint het ontwerpen. Zonder dit
had vak twee een stocklandschap getoond en had het bericht er af uitgezien.

Omdat het om het huis van een klant gaat, vraagt de skill ook of de klant het
goed vindt dat zijn woning herkenbaar in beeld komt. Ray bevestigt dat.

---

## Ontwerpen, regel voor regel

Regel 1 start drie kandidaten tegelijk, exporteert alle drie naar vaste PNG's
en elk ervan wordt bekeken. Kandidaat 2 komt terug met de kop in standaard
lorem-ipsumtekst van het sjabloon: alleen die kandidaat wordt opnieuw gemaakt,
niet de regel. Drie goede opties worden als één carrousel getoond, Ray kiest
er een, dan 30 seconden pauze voor regel 2.

Bij regel 4 geeft Canva een limietfout. Eerste keer deze sessie, dus 60
seconden wachten en die ene kandidaat opnieuw proberen. Het lukt. Er wordt Ray
niets gemeld over een korte piek; het kost een minuut en geen besluit.

Was het een tweede keer gebeurd, dan was de run gestopt met de vraag:

```
Canva remt ons af. Zo staat het:
  Gemaakt:  berichten 1 t/m 4 (12 ontwerpen)
  Over:     berichten 5 en 6 (6 ontwerpen nog niet gemaakt)

  1. Voor de laatste twee naar één kandidaat elk: nu klaar
  2. Pauzeren en over een uur verder als het quotum weer aangevuld is
  3. Hier stoppen en met wat er is door naar de bijschriften
```

---

## Tekst, in de stem van Ray

Vóór elk bijschrift verankerd op het profiel, niet alleen vóór het eerste.

08-07, Instagram:

```
Dat ratelen als de airco aanslaat, is meestal de ventilator, niet de
compressor. Goedkoop te verhelpen als je er op tijd bij bent. Niet goedkoop
als je dat niet bent.

Doet die van jou het ook? Stuur ons een filmpje, we horen het meestal al aan het geluid.

#airco #onderhoud #okonkwoinstallatie
```

Korte zinnen, spreektaal, in regel twee al ter zake. Wat er niet in staat:
"neem gerust contact op", "we zijn enthousiast", "oplossingen". Die staan op
zijn lijst van dingen die nooit mogen, en dat zou het eerste zijn wat hij had
aangewezen.

11-07, mail, alleen tekst, Canva er nergens bij:

```
Onderwerp: Je onderhoudscontract loopt op 1 augustus af
Voorvertoning: Je hoeft niets te doen, tenzij je iets wilt wijzigen

Hoi Dana,

Kort gezegd: je contract wordt op 1 augustus verlengd tegen hetzelfde tarief
als vorig jaar. Je hoeft niets te doen.

Heb je er een unit bij gekregen of wil je over naar het zakelijke contract?
Laat het me vóór de 25e weten, dan pas ik het aan.

Groet, Ray
```

(Dat het tarief gelijk blijft, staat in deze mail omdat Ray dat opgaf. Zonder
die bevestiging komt er geen tarief in.)

---

## Klaarzetten

HubSpot Starter betekent geen klaarzetten van socialmediaberichten, dus de CSV-route draait:

```
Je HubSpot-abonnement heeft geen planning voor social, dus hier is een CSV die
je in Buffer of Later kunt importeren, met dezelfde data, bijschriften en afbeeldingen:

  content-calendar-juli.csv

Twee dingen om te weten voordat je importeert:
  - De Facebook-regel van 08-07 hergebruikt de Instagram-afbeelding, bijgesneden tot 1200×630
  - Er wordt niets gepubliceerd tot jij importeert en op inplannen klikt

De mail voor 11-07 staat hierboven. Plak hem in je mailtool als je zover
bent; ik heb hem nergens in een wachtrij gezet.
```

---

## Run 2: drie weken later

De planning wordt eerst geopend, niet opnieuw gebouwd:

```
Sinds we elkaar spraken:
  Gepubliceerd:   6 berichten (08-07 t/m 25-07)
  Nog ingepland:  2 berichten (t/m 29-07)
  Gat vanaf:      30-07

Het voor-en-na van de Kerkstraat kreeg veruit de meeste reacties. Zal ik
vanaf 30-07 verlengen met meer bewijsberichten, zelfde twee per week?
```

Dat is het verschil tussen een campagnegenerator en een contentaanpak.
