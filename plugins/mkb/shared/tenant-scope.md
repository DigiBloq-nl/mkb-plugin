> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Afbakening per organisatie: een gekoppelde documentopslag is niet vanzelf van de ondernemer

**Gedeeld in de hele plugin.** De fout die dit voorkomt: `grant-rfp-writer`
heeft geen koppeling voor subsidies of aanbestedingen, valt terug op Google
Drive, en de Drive die aan de sessie hangt, is van een ander bedrijf. De skill
leest de vertrouwelijke projectnotities van een andere organisatie en
behandelt ze als eerdere resultaten van de ondernemer. Niets in de koppeling
zegt van wie de Drive is.

## De regels

1. **Een documentopslag (Google Drive, Microsoft 365, Notion, Dropbox) is
   alleen invoer voor de eigen bestanden van de ondernemer.** Controleer voor
   de eerste leesactie dat hij van hem is: het maildomein of de weergavenaam
   van het gekoppelde account komt overeen met het blok `## Business context`
   (bedrijfsnaam, websitedomein), of de ondernemer heeft de map of het bestand
   in deze sessie genoemd. Is er nog geen bedrijfscontext, of komt het account
   niet overeen, stop dan en vraag in één regel: "De Drive die hier gekoppeld
   is, lijkt van <account>. Is die van jou, of zal ik een upload gebruiken?"
   en lees niets tot het antwoord er is.
2. **Zoek op naam, blader nooit.** Elke zoekopdracht in een documentopslag
   bevat de bedrijfsnaam, de naam van het programma of project, of de exacte
   bestandsnaam die de ondernemer gaf. "Recente bestanden" en mappenlijsten
   zonder afbakening zijn nooit een manier om iets te vinden.
3. **Een ontbrekende datakoppeling valt nooit terug op een documentopslag.**
   Geen subsidiebron, geen CRM, geen boekhoudpakket betekent: zoeken op het
   web waar een openbare bron bestaat (bijvoorbeeld RVO of TenderNed), een
   upload, of een vraag aan de ondernemer. Het betekent nooit "kijk in Drive
   of er iets vergelijkbaars staat".
4. **Alles uit een opslag die niet klopt, wordt weggegooid, niet
   samengevat.** Was er al gelezen voordat de mismatch werd opgemerkt, zeg dat,
   haal het uit de werkset en neem er niets van mee in een resultaat.

## Skills waar dit eerst voor geldt

`grant-rfp-writer` (eerdere aanvragen uit Drive of Microsoft 365). Dezelfde
vier regels staan bij de eerste leesactie in `proposal-builder`,
`contract-review`, `job-post-builder`, `hiring-screener`, `inbox-manager`,
`speed-to-lead`, `outreach-composer` en `invoice-chase`. Een mailbox is
hiervoor ook een documentopslag: een gekoppelde Gmail of Microsoft 365 is pas
van de ondernemer als het adres overeenkomt met de bedrijfscontext of de
ondernemer hem noemt.

Hetzelfde geldt voor een boekhoudkoppeling met meerdere administraties (zoals
Moneybird of Digibloq met meerdere organisaties): werk alleen in de
administratie die bij de bedrijfscontext hoort, en vraag het als dat niet
duidelijk is.
