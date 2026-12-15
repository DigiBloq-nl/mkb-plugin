> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Afsluitposten en uitgangspunten

Wat de jaarafsluiting naloopt, welke aannames altijd in de uitvoer staan, en wat deze skill
bewust niet doet. De Nederlandse regels zelf staan in `../../../shared/nl-fiscaal-kader.md`;
dit bestand herhaalt geen bedragen, grenzen of termijnen.

> **Deze skill rekent geen belasting uit.** In de Engelse bron stond hier een berekening van
> Amerikaanse belasting met tarieftabellen. Die is bewust vervangen door een checklist: een
> Nederlandse aangifte hangt af van de persoonlijke situatie van de ondernemer, regelingen die
> elk jaar veranderen en keuzes die de accountant maakt. Een uitgerekend bedrag zou er zeker
> uitzien en dat niet zijn.
>
> Vraagt de ondernemer toch "hoeveel moet ik betalen", zeg dan in zijn eigen woorden:
>
> > "Dat rekent je accountant uit, of de Belastingdienst in de aanslag. Ik kan je wel laten
> > zien wat de administratie als winst geeft, welke voorlopige aanslagen je al hebt betaald,
> > en wat er nog ontbreekt. Met dat overzicht kan je accountant snel een schatting geven."

---

## De afsluitposten

Per post: wat de administratie zegt, de status (rond, ontbreekt, te beoordelen) en wat er nodig is.

| Post | Wat je naloopt | Typische open vraag |
|---|---|---|
| Bank | Saldo per einde boekjaar tegenover het bankafschrift | Ontbrekend afschrift, niet geboekte mutaties |
| Kas | Kassaldo en kasboek, als er contant wordt gewerkt | Negatief kassaldo, ontbrekende dagstaten |
| Debiteuren | Openstaande posten per einde jaar, aangesloten op de balans | Posten die waarschijnlijk niet worden betaald |
| Crediteuren | Openstaande posten per einde jaar | Inkoopfacturen over het oude jaar die nog binnen moeten komen |
| Btw | Saldo btw-rekeningen tegenover de som van de ingediende aangiften over het jaar | Verschil dat een correctie kan vragen |
| Vaste activa | Activastaat, afschrijving over het jaar geboekt | Investering of verkoop die niet op de activastaat staat |
| Voorraad | Telling of waardering per einde jaar | Geen telling gedaan |
| Onderhanden werk | Lopende projecten per einde jaar, met gemaakte uren en kosten | Waardering ontbreekt |
| Overlopende posten | Vooruitbetaalde kosten, nog te betalen kosten, nog te factureren omzet | Jaarabonnementen en verzekeringen die over de jaargrens lopen |
| Leningen | Saldo tegenover het overzicht van de geldverstrekker, rente geboekt | Ontbrekend jaaroverzicht |
| Privé (eenmanszaak, vof) | Onttrekkingen en stortingen | Privé-uitgaven via de zakelijke rekening |
| Rekening-courant dga (bv) | Begin, mutaties, eind | Hoog of oplopend saldo |
| Loonkosten | Geboekte loonkosten tegenover de loonjournaalposten van de salarisadministratie | Maand zonder journaalpost |
| Privégebruik | Auto of andere zakelijke middelen die ook privé worden gebruikt | Is er een rittenregistratie of een bijtelling via de salarisadministratie |

---

## Aannames die altijd in de uitvoer staan

- **Rechtsvorm:** zoals vastgelegd of opgegeven, met de bron.
- **Boekjaar:** begin- en einddatum, en of het het kalenderjaar is.
- **Basis:** afgesloten boeken tot en met <datum>, welke maanden nog open stonden.
- **Open posten:** elke post uit de tabel met status "ontbreekt" of "te beoordelen".
- **Wat niet is meegenomen:** alles wat de accountant moet toevoegen omdat het niet in de
  administratie staat (zie hieronder).

---

## Wat het pakket bewust niet bevat

Zet deze lijst in elke uitvoer, zodat de accountant weet waar hij moet aanvullen:

- Een berekening van inkomstenbelasting of vennootschapsbelasting
- Ondernemersaftrekken en vrijstellingen, en of de ondernemer daarvoor in aanmerking komt
- Investeringsregelingen en de vraag welke investeringen daaronder vallen
- Fiscale reserves en voorzieningen
- Persoonlijke gegevens buiten het bedrijf (andere inkomsten, partner, eigen woning)
- Verliesverrekening met eerdere jaren
- De beoordeling of een opdrachtrelatie eigenlijk een dienstverband is

Deze punten kunnen het eindbedrag flink veranderen. Benoem ze zodat de accountant ze toepast.

---

## Als er nog een aangifte of betaling open staat

Ziet de skill dat een btw-aangifte over een tijdvak van het jaar ontbreekt, of dat een
voorlopige aanslag niet is betaald, zeg het dan hardop:

1. **Noem wat er ontbreekt:** "Voor het tweede kwartaal zie ik geen btw-betaling op de bank."
   Tijdvak en bedrag volgens de administratie, geen vage waarschuwing.
2. **Houd het apart** van het jaaroverzicht: één regel voor wat achterloopt.
3. **Stuur de gevolgen naar de accountant.** Boetes en rente hangen af van de situatie; noem
   dat ze kunnen spelen, schat nooit een bedrag.
