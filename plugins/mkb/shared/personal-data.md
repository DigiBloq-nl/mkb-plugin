> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Persoonsgegevens (AVG): wat de bron nooit verlaat

**Gedeeld in de hele plugin.** Gekoppelde systemen voor salaris, personeel,
belasting, boekhouding, betalingen en klantenservice geven meer over een
persoon terug dan een resultaat ooit nodig heeft. De regel is in elke skill
dezelfde, in de geest van de AVG (dataminimalisatie en doelbinding): gebruik
een veld om het werk te doen, neem het nooit over.

---

## Nooit overgenomen, in geen enkele uitvoer

Niet in de chat, niet op een HTML-pagina, niet in een Notion- of Canva-pagina,
niet in een spreadsheet, niet in een CRM-notitie, niet in een conceptmail,
niet in een logregel:

- **Burgerservicenummers (BSN)** en andere persoonlijke identificatienummers.
  Het BSN mag alleen worden verwerkt waar de wet dat toestaat (bijvoorbeeld in
  de salarisadministratie); deze plugin neemt het nooit over.
- Geboortedatums.
- Woonadressen van medewerkers en zzp'ers. Een werklocatie mag wel.
- Volledige kaartnummers, CVC-codes en vervaldatums. De laatste vier cijfers
  identificeren een kaart; meer is nooit nodig.
- Volledige rekeningnummers (IBAN) van het bedrijf of van iedereen die het
  betaalt. De laatste vier cijfers of de naam van de bank is de grens.
- Kopieën of nummers van paspoort, identiteitskaart of rijbewijs, en alles uit
  een identiteitscontrole bij indiensttreding.
- **Bijzondere persoonsgegevens** (gezondheid, godsdienst, afkomst, politieke
  voorkeur, vakbondslidmaatschap, seksuele geaardheid) en strafrechtelijke
  gegevens.

Als een toolresultaat een van deze velden bevat (gegevens van medewerkers in
een salarispakket, een leveranciers- of kaartrecord met het volledige nummer),
wordt het gelezen voor de stap die het nodig heeft en daarna losgelaten. Het
wordt niet in werkaantekeningen gezet, niet ter bevestiging herhaald en niet op
een pagina achtergelaten.

---

## Alleen in de uitvoer die het nodig heeft

- **Loon per persoon** (uurloon, uren, bruto, netto, inhoudingen) verschijnt
  alleen in uitvoer voor salaris en belasting: `payroll-prep`,
  `plan-payroll`, `tax-season-organizer` en de journaalregels in
  `month-end-prep`. Nooit in een overzicht, een stand van zaken, een
  wervingsresultaat of een concept voor een klant.
- **Medische gegevens, verzuim, de reden van verlof en andere gevoelige
  kenmerken** uit een cv, een verlofaanvraag of een ticket worden niet
  meegenomen in een score, notitie of uitvoer. De regels voor eerlijke
  selectie van `hiring-screener` gelden.
- **Contactgegevens van klanten** gaan alleen waar de stap van de skill ze
  heen stuurt: het leidende CRM, of het concept aan die klant. Nooit in een
  bericht in een gedeeld kanaal of op een pagina voor een breder publiek.

---

## Als de ondernemer er toch om vraagt

Zeg dat de plugin dat veld niet overneemt en verwijs naar het bronsysteem, waar
het onder zijn eigen toegangsbeheer staat. Eén regel, geen preek.

---

## Skills waar dit eerst voor geldt

`payroll-prep`, `plan-payroll`, `hiring-screener`, `tax-season-organizer`,
`ap-processor`, `ticket-deflector` en `month-end-prep`. Elke andere skill past
het toe zodra een koppeling een van de velden hierboven teruggeeft.

Dit bestand is een werkregel voor de plugin, geen juridisch advies over de
AVG. Voor de verplichtingen van het bedrijf zelf (verwerkingsregister,
verwerkersovereenkomsten, bewaartermijnen) zie `shared/nl-fiscaal-kader.md`
en laat het controleren door een adviseur.
