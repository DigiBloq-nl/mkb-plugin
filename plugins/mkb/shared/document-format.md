> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Voorkeur voor documentformaat: standaard en uitzondering

**Geldt voor:** skills die de ondernemer een document geven dat buiten het
gesprek wordt gebruikt: een offerte, een vacaturetekst, een sollicitatiepakket.
Het gaat niet over overzichten, bellijsten of iets wat in de chat één keer
wordt gelezen en uitgevoerd; daarvoor geldt de opleverregel van
`shared/artifact-style.md`, en dit bestand verandert die niet.

---

## De voorkeur

Eén keer ingesteld tijdens `smb-onboard`, opgeslagen in het sessiegeheugen als
de regel `Output preference` van het blok `## Business context` (de opmaak van
het blok staat in `skills/smb-onboard/reference/onboard-checklist.md`). De zes
opgeslagen waarden zijn `visual artifacts`, `docx`, `md`, `notion`, `canva`,
`best for skill`; de zes keuzes hieronder horen daar in die volgorde bij.

Zes opties, als meerkeuzevraag:

- **Een opgemaakte pagina hier (HTML-artifact)**: de standaard, en wat de
  meeste ondernemers meestal willen. Makkelijk te bekijken, makkelijk een link
  van te delen, niets te downloaden.
- **Word-documenten (.docx)**: voor wie afdrukt, als bijlage mailt of in Word
  wil bijwerken voor het versturen.
- **Platte tekst of markdown**: voor wie inhoud in eigen systemen plakt (een
  vacaturesite, een sollicitatiesysteem, een website) in plaats van een
  bestand te versturen.
- **Notion-pagina's**: het document wordt een pagina via de Notion-koppeling,
  op een plek die de ondernemer noemt, zonder ooit een bestaande pagina te
  overschrijven. Is Notion deze run niet gekoppeld, zeg dat en val terug op de
  HTML-pagina; houd het resultaat niet tegen. De schrijfregels zijn dezelfde
  als die `shared/artifact-style.md` geeft voor de voorkeur `notion`.
- **Canva Docs**: het document wordt een Canva Doc via de Canva-koppeling, elke
  run een nieuw ontwerp, met de datum in de naam en de inhoud letterlijk
  overgenomen. Is Canva deze run niet gekoppeld, zeg dat en val terug op de
  HTML-pagina; houd het resultaat niet tegen. De schrijfregels en de grenzen
  aan de inhoud (geen tabellen, grafieken of links in een Canva Doc) zijn die
  van `shared/artifact-style.md` voor de voorkeur `canva`.
- **Wat op dat moment past**: de ondernemer laat het per document aan het
  oordeel over. Behandel dit hetzelfde als geen voorkeur.

## De standaard

**Geen opgeslagen voorkeur, of "wat op dat moment past", betekent een
HTML-pagina.** Elke skill die onder dit bestand valt, maakt standaard alleen
een pagina in huisstijl, tenzij de opgeslagen voorkeur iets anders zegt of een
bestemming hoe dan ook een echt bestand vereist (hieronder).

## De uitzondering: wanneer een echt bestand altijd nodig is

Een voorkeur voor HTML schrapt nooit een bestand dat het *proces* vereist; ze
schrapt alleen bestanden die er puur uit gemak waren. Concreet:

- **Digitaal ondertekenen** (DocuSign) heeft een echt document nodig om bij te
  voegen. Maak het ook als de voorkeur alleen HTML is, en zeg dat in één regel:
  *"Voor DocuSign is een echt bestand nodig, dus ik maak de .docx. De pagina
  staat er ook om eerst door te lezen."*
- **Een bestemming die alleen een bestand accepteert** (het uploadveld van
  een vacaturesite, het indienformat van een subsidieportaal of TenderNed)
  werkt op dezelfde manier: de eis van de bestemming gaat voor, één keer
  duidelijk gezegd.

Dat onderscheid is de kern van dit bestand: **de voorkeur bepaalt de
gemakskopie; een echte eis van buiten is nooit optioneel.**

## Skills waar dit nu voor geldt

- `proposal-builder`, stap 5. DOCX en PDF worden alleen gemaakt als de
  voorkeur erom vraagt; de HTML-pagina is de standaard en wordt altijd
  aangeboden.
- `job-post-builder`: de vacaturetekst en de gespreksleidraad volgen de
  voorkeur (ze worden meestal geplakt of gelezen, niet gearchiveerd); de
  aanbiedingsbrief blijft standaard een echt bestand omdat fase 6 hem naar
  DocuSign stuurt. Dat is de uitzondering hierboven, geen afwijking ervan.

**Bewust niet aangeraakt:** de DOCX met wijzigingen van `contract-review` (een
opmaak voor juristen waar de ondernemer zelf om vraagt, geen standaard), de
XLSX van `report-builder` en `report-pack` (een werkbijlage met data, geen
keuze in stijl), en `grant-rfp-writer` (het subsidieportaal of de
aanbestedende dienst bepaalt het indienformat, niet de ondernemer). Een
persoonlijke voorkeur toepassen op een bestand dat een derde in een vast
formaat eist, zou de verkeerde oplossing zijn.

## Als de voorkeur niet is ingesteld wanneer een skill draait

Vraag het één keer, kort, zoals bij elk ander ontbrekend gegeven:
*"Even snel: wil je dit als pagina hier, als Word-document, als Notion- of
Canva-pagina, of hangt het ervan af?"*
Sla het antwoord op als de regel `Output preference` in het blok
`## Business context`, zodat het nooit opnieuw wordt gevraagd. Houd het
resultaat er niet op tegen: gebruik deze run de HTML-pagina als de ondernemer
midden in een taak zit en liever later antwoordt.
