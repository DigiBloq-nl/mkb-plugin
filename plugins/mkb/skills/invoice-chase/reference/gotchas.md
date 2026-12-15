> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen

Bekende manieren waarop invoice-chase misgaat.

---

**De klant betaalde per overboeking of iDEAL: niet zichtbaar in PayPal.**

De PayPal-vergelijking ziet alleen PayPal-betalingen. Een klant die per
overboeking, iDEAL of via Mollie betaalde, kan nog als openstaand in de
debiteuren staan zolang de bank niet in het boekhoudpakket is verwerkt. Zet
dat in de samenvatting: "Alleen PayPal-geschiedenis; overboekingen en
iDEAL-betalingen niet gecontroleerd." Laat de ondernemer bevestigen voordat
er iets wordt verstuurd. Is de bank recent ingelezen in het boekhoudpakket,
zeg dan tot welke datum.

---

**De debiteuren bevatten interne of testrelaties.**

Sommige administraties hebben interne factuurrelaties of testrecords in de
debiteuren. Filter vóór het opstellen klanten weg waarvan het maildomein
gelijk is aan dat van de ondernemer, en markeer elke klantnaam met "Test",
"Intern" of "Demo" erin.

---

**Meerdere vervallen facturen van dezelfde klant: stuur maar één mail.**

Stel in één reeks nooit twee aparte herinneringen op voor dezelfde klant.
Voeg alle vervallen facturen samen in één mail met een totaalbedrag en een
lijst met factuurnummers. Twee mails aan dezelfde persoon in één reeks komt
rommelig over en kan in een spamfilter belanden.

---

**Een herinnering via PayPal mislukt bij klanten zonder PayPal-account.**

Herinneringen via PayPal werken alleen als de klant een actief PayPal-account
heeft. Geeft PayPal een fout bij het versturen, zet dan een conceptmail klaar
en meld dat: "Versturen via PayPal mislukt voor [klant]; in plaats daarvan
klaargezet als concept in [mailprogramma]." Laat de herinnering nooit
stilletjes vallen.

---

**Stripe en het boekhoudpakket kunnen dezelfde factuur hebben.**

Is Stripe gekoppeld en staat een klant zowel in de debiteuren van het
boekhoudpakket als bij de vervallen posten in Stripe, dan kan het dezelfde
factuur in twee systemen zijn. Vergelijk eerst op factuurnummer; is er geen
match op nummer, vergelijk dan op bedrag plus vervaldatum. Bij twijfel: meld
het aan de ondernemer en stuur maar één herinnering, niet twee.

---

**De PayPal-API geeft een 429-fout (snelheidslimiet).**

De PayPal-koppeling beperkt het aantal aanvragen streng als de gevraagde
periode breed is. De meest voorkomende oorzaak is 14 tot 30 dagen aan
transacties in één aanroep opvragen.

*Oplossing:* vraag altijd op met `transaction_status: S` (alleen afgerond) en
een **periode van 7 dagen** tot en met vandaag. Dat is de standaard in de
werkwijze.

*Opnieuw proberen:* geeft een opvraging over 7 dagen een 429, probeer het dan
meteen opnieuw met een **periode van 3 dagen**. Een smallere periode maakt het
antwoord kleiner en lukt meestal.

*Terugval:* geeft ook de poging met 3 dagen een 429, sla de PayPal-vergelijking
deze run dan helemaal over. Markeer elke klant in de reeks in de
overzichtstabel met "PayPal niet beschikbaar, zelf controleren". Ga verder met
de score op basis van alleen het boekhoudpakket. Laat het voorbehoud nooit
stilletjes vallen: de ondernemer moet weten dat de vergelijking is
overgeslagen voordat hij iets laat versturen.

---

**Een consument krijgt incassokosten zonder 14-dagenbrief.**

Een herinnering die incassokosten aankondigt of rekent bij een consument,
zonder dat eerst een geldige 14-dagenbrief is verstuurd, kan ertoe leiden dat
de ondernemer die kosten niet mag rekenen. Zet nooit incassokosten in een
gewone herinnering. Stel bij een consument de 14-dagenbrief voor als aparte
stap (`tone-matching.md`) en laat de inhoud controleren
(`../../../shared/nl-fiscaal-kader.md`).

---

**Een betaallink of IBAN in de herinnering verzinnen.**

Een herinnering zonder betaalgegevens is onhandig; een herinnering met een
verkeerd rekeningnummer is schadelijk. Neem de betaallink en het IBAN alleen
uit de factuur of het boekhoudpakket. Zijn ze er niet, laat de plek dan leeg
en zeg dat de ondernemer ze moet invullen.
