> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen

## Valkuil: samenhang verwarren met oorzaak

De verkoopgegevens laten zien dat een product in maart piekte. Dat betekent niet dat de marketing in maart dat veroorzaakte; het kan seizoensvraag zijn.

**Waarom het telt:** Push je een blijver hard omdat hij één keer goed verkocht, dan verspil je creatieve energie aan iets wat niet echt aanslaat.

### ✗ Fout
"Van product X gingen er in maart 10 over de toonbank. Push X hard in mei, want maart werkte."

### ✓ Goed
"Product X verkoopt goed in maart. Kijk of dat seizoensvraag is (cadeaus rond een vast moment?) of een eenmalige piek. Is het seizoen, zet het dan klaar voor maart volgend jaar. Is het eenmalig, hang er dan niet te veel aan op."

---

## Valkuil: producten met lage snelheid en hoge marge negeren

Omzet is verleidelijk. Een dienst met weinig volume en hoge marge (zoals advies) levert misschien minder totale omzet op dan een goedkoop massaproduct, maar is veel winstgevender.

**Waarom het telt:** Staar je je blind op volumewinnaars en negeer je margeleiders, dan geef je drukte voorrang boven winst.

### ✗ Fout
"Dienstenpakketten brachten in totaal € 500 op, productbundels € 2.000. Push de bundels."

### ✓ Goed
"Vraag: wat levert per stuk de meeste winst op? Dienstenpakketten hebben misschien 70% marge × € 500 = € 350 winst. Productbundels misschien 20% marge × € 2.000 = € 400 winst. Dan is het een ander verhaal." (De marges hier zijn een rekenvoorbeeld; gebruik de echte marges uit de administratie of vraag ze.)

---

## Valkuil: seizoenspatronen die niet bij jouw niche passen

"De detailhandel piekt in november en december" klopt voor velen, maar niet voor iedereen. Een administratiekantoor heeft het druk rond de aangiftetermijn voor de inkomstenbelasting in het voorjaar; een zwembadbouwer piekt in het voorjaar en de vroege zomer.

**Waarom het telt:** Algemene patronen sturen je de verkeerde kant op. Vraag de ondernemer altijd: "Klopt dit seizoenspatroon met jouw praktijk?"

### ✗ Fout
"Volgens algemene patronen is het vierde kwartaal de piek in de detailhandel. Je bent een zwembadbouwer. Push toch hard in het vierde kwartaal."

### ✓ Goed
"Zwembadbouwers pieken meestal van mei tot augustus. De patronen voor het vierde kwartaal gelden hier niet. Laat het bevestigen: 'Pieken jouw verkopen van mei tot augustus?'"

---

## Valkuil: het totaalbeeld missen

"Wat verkoopt er" kan gaan over omzet, marge, snelheid, klantwaarde over de hele relatie of klantbehoud. Verschillende maatstaven vertellen verschillende verhalen.

**Waarom het telt:** Kies je de verkeerde maatstaf, dan geef je voorrang aan producten die één keer goed lijken maar geen terugkerende klanten opleveren.

### ✗ Fout
Aannemen dat "bestseller" = hoogste omzet. Alleen op omzet rangschikken.

### ✓ Goed
"Hoe meet jij succes? Omzet? Winst? Klantwaarde? Herhaalaankopen?" Rangschik daarna op de maatstaf die hij kiest, of combineer meerdere maatstaven voor evenwicht.

---

## Valkuil: geen rekening houden met de voorraad

Een product kan als warme broodjes over de toonbank gaan, maar is de voorraad laag, dan geeft hard pushen uitverkochte artikelen en teleurstelling.

**Waarom het telt:** Je wilt verkoop aanjagen, geen klanten teleurstellen.

### ✗ Fout
"Product X verkoopt sterk. Push X harder."

### ✓ Goed
"Product X verkoopt sterk, maar er zijn nog 5 stuks. Melding: 'Controleer de voorraad voordat je pusht. Overweeg een vergelijkbaar alternatief te promoten, of wacht tot er nieuwe voorraad is.'"

---

## Valkuil: branche onbekend bij het eerste gebruik

Nieuwe gebruikers hebben hun bedrijfsprofiel vaak niet volledig ingevuld (branche, bedrijfsnaam). Ga je dan op aannames over de branche af, dan krijgt de briefing seizoenspatronen die niet kloppen.

**Waarom het telt:** Een briefing op een verkeerde aanname kost de ondernemer een maand content in de verkeerde richting. Een korte vraag vooraf voorkomt dat.

### ✗ Fout
Gebruiker: "Wat moet ik posten?"
Skill: [neemt "detailhandel" aan omdat dat het meest voorkomt] → briefing met november als piek voor een zwembadbouwer

### ✓ Goed
Gebruiker: "Wat moet ik posten?"
Skill: [kijkt in de bedrijfsgegevens] → branche = onbekend
Skill: "Ik heb je branche nodig om de juiste seizoenspatronen te gebruiken. In welke branche zit je?"
Gebruiker: [noemt de branche]
Skill: [gebruikt het antwoord voor deze briefing; wijzigt het profiel in het boekhoudpakket niet zelf]

---

## Valkuil: samenvattingsvelden uit het boekhoudpakket vertrouwen

Een rapport uit het boekhoudpakket kan een samenvatting hebben die de eigen regels tegenspreekt, of een beperkte opvraging die haar deel als geheel meldt.

**Waarom het telt:** Een verkeerd totaal maakt van een bestseller een blijver of omgekeerd.

### ✗ Fout
Het totaal uit het samenvattingsveld overnemen als omzet per product.

### ✓ Goed
Tel de regels zelf op en volg [`../../../shared/boekhoudpakket-valkuilen.md`](../../../shared/boekhoudpakket-valkuilen.md).

---

## Valkuil: PayPal remt af bij herhaalde aanroepen

Roep je `list_transactions` vaak snel achter elkaar aan (bijvoorbeeld in een lus over periodes), dan kan PayPal afremmen en 429-fouten geven.

**Waarom het telt:** Zonder herhaallogica valt de skill halverwege de analyse om, terwijl hij rustig zou moeten terugschakelen.

### ✗ Fout
list_transactions aanroepen → 429-fout → skill valt om

### ✓ Goed
list_transactions aanroepen → 429-fout → 30 seconden wachten → opnieuw proberen → nog steeds geblokkeerd: bied een uitweg aan: "PayPal remt tijdelijk af. Wil je overstappen op je boekhoudpakket of Shopify, of doorgaan met de gedeeltelijke gegevens?"
