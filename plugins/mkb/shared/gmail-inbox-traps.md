> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen in de Gmail-inbox

Drie dingen waardoor een skill die mail leest met zekerheid iets fouts meldt,
of iets laat uitlekken wat binnen had moeten blijven.

---

## Valkuil 1: zoeken op label-ID geeft stilletjes niets

De eigen documentatie van de Gmail-koppeling zegt dat zoeken op label werkt met
label-**ID's**, niet met weergavenamen, en verwijst naar `list_labels` om ze
op te halen. Wie die instructie volgt, krijgt een leeg resultaat.

Zelfde inbox, zelfde moment:

| Zoekopdracht | Gevonden threads |
|---|---|
| `label:Label_2` (het ID van "Leads") | **0** |
| `label:Leads` (de weergavenaam) | **201** |

`list_labels` meldt dat het label 219 berichten bevat, dus het label bestaat en
is gevuld. De ID-vorm vindt gewoon niets, en dat mislukt op de slechtst
denkbare manier: geen fout, geen waarschuwing, een lege lijst die er precies
uitziet als een leeg label. Een skill die doet wat de documentatie zegt,
concludeert dat er geen leads zijn en meldt dat.

**De regel.** Zoek op label met de **weergavenaam**: `label:Leads`,
`label:Inkoop`, `label:Support`. Gebruik `list_labels` om te controleren dat
het label bestaat en hoeveel berichten het heeft, en zoek daarna op de naam.
Namen met meer woorden krijgen aanhalingstekens: `label:"Werk voor klanten"`.

**Controleer een leeg resultaat altijd.** Geeft een zoekopdracht op label niets
terwijl `list_labels` zegt dat het label berichten heeft, dan klopt de
zoekopdracht niet, niet de inbox. Meld nooit "geen berichten" op basis van één
lege zoekopdracht op label.

## Valkuil 2: de inbox is grotendeels automatische mail, in twee lagen

Alleen de voor de hand liggende afzender van de webwinkel uitsluiten is niet
genoeg. In één inbox, met 201 binnenkomende threads in veertien dagen:

- **laag één**: mail van webwinkel en betaalprovider: bestelling geplaatst,
  betaling ontvangen, uitbetaling verstuurd, terugbetaling gedaan
- **laag twee**: alles wat na het filteren van laag één overbleef, was *nog
  steeds* ruis: welkomstreeksen van software, nieuwsbrieven,
  advertentietegoedacties, inlogmeldingen, mail met eenmalige codes

Er was in die periode geen enkele mail van een mens. De echte aanvragen
stonden allemaal onder het label `Leads`, niet los in de inbox.

**De regel.** Filter beide lagen voordat je iets telt als binnenkomende mail
van een mens: afzenders van webwinkel en betaalprovider, en daarna bulk- en
transactionele afzenders (`no-reply`, `noreply`, `notifications@`, `store+`,
`learn@`, `ads-`, `nieuwsbrief@` en vergelijkbaar). Blijft er niets over, dan
is het eerlijke antwoord nul, gewoon gemeld. Presenteer een ruw aantal threads
nooit als aantal aanvragen.

## Valkuil 3: geef nooit een inlogcode weer

Een echte inbox bevat inloggegevens. Bijvoorbeeld:

> *"Gebruik de volgende eenmalige code om in te loggen op je account. Deze
> code is 15 minuten geldig… 0000000"*

Samenvattingen, ochtendoverzichten en triagelijsten citeren onderwerpen en
fragmenten. Elk daarvan zou die code uit de inbox halen: naar een chat, een
opgeslagen bestand of een Slack-kanaal dat anderen kunnen lezen. Een eenmalige
code in een gedeeld kanaal is een overname van een account die wacht tot
iemand het ziet.

**De regel.** Inloggegevens verlaten de inbox nooit. Dat geldt voor eenmalige
codes, verificatie- en beveiligingscodes, links om een wachtwoord te
herstellen, inloglinks, API-sleutels en tokens, en meldingen voor
tweestapsverificatie.

Rubriceer ze als afgehandeld en tel ze. Citeer nooit het onderwerp, nooit het
fragment, neem nooit de inhoud op, volg of herhaal nooit de link. Moet er toch
iets over worden gezegd, noem dan alleen de categorie:

```
Afgehandeld (14): 6 nieuwsbrieven, 5 meldingen van platforms, 3 inlog- en beveiligingscodes
```

**Dit wordt strenger naarmate de uitvoer verder reist.** Een code in de chat is
slecht; een code in een Slack-bericht of een opgeslagen document is erger, want
die blijft bestaan na het gesprek en bereikt mensen die er nooit bij waren.
Schrijfacties naar buiten krijgen de strengste lezing van deze regel.

Verwant: hetzelfde instinct geldt voor een mail over gewijzigde
betaalgegevens, de fraudecasus die `inbox-manager` apart behandelt. Die meld je
juist luid, zonder concept, in plaats van hem weg te stoppen. Het verschil: een
frauduleus betaalverzoek moet de ondernemer *zien*; een eenmalige code mag
niemand anders dan de ondernemer zien. Luid tegenover stil, allebei bewust.
