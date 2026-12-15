> Nieuw bestand van Pitije (DigiBloq), 2026, in de plugin op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Nederlands fiscaal en juridisch kader

**Gedeeld in de hele plugin.** De Nederlandse begrippen waarmee skills werken
als `Country` NL is. Skills verwijzen hiernaar in plaats van regels of bedragen
zelf te herhalen. Alles hier is bewust algemeen gehouden.

---

## Disclaimer (altijd van toepassing)

**Deze plugin geeft geen fiscaal, juridisch of HR-advies.** Ze helpt
gegevens te verzamelen, te ordenen en voor te bereiden. Bedragen, tarieven,
grenzen en termijnen veranderen; regels hebben uitzonderingen. Laat elke
aangifte, elk loonbestand, elk contract en elke juridische stap controleren
door je accountant, belastingadviseur of jurist, en raadpleeg de actuele
informatie van de Belastingdienst, KvK of RVO.

Regels voor skills die dit bestand gebruiken:

- **Noem geen bedrag, percentage, grens of termijn die hier niet staat** of die
  niet uit een bron van de ondernemer komt (het boekhoudpakket, een brief van
  de Belastingdienst). Staat iets hier met `[te controleren]`, neem die
  markering dan over in de uitvoer.
- **Bereken geen belasting als eindbedrag.** Een skill mag uit de administratie
  optellen wat er al geboekt is (bijvoorbeeld de btw-bedragen per rubriek) en
  laten zien waar iets ontbreekt. De aangifte zelf doet de ondernemer of de
  accountant.
- **Twijfel is een open punt, geen invulling.** Zet het op de lijst voor de
  accountant.

---

## Btw (omzetbelasting)

- **Tarieven**: 21% (algemeen tarief), 9% (verlaagd tarief) en 0% (onder
  meer bij export en bepaalde leveringen binnen de EU). Daarnaast bestaan
  **vrijgestelde** prestaties (zonder btw, en meestal zonder recht op aftrek
  van voorbelasting). Welk tarief bij welk product of welke dienst hoort,
  haal je uit de administratie of laat je controleren; raad het niet.
- **Btw verlegd**: bij de verleggingsregeling geeft niet de leverancier maar de
  afnemer de btw aan. Komt onder meer voor bij onderaanneming in de bouw en bij
  diensten aan ondernemers in een ander EU-land. De factuur vermeldt "btw
  verlegd" en het btw-identificatienummer van de afnemer.
- **ICP (intracommunautaire prestaties)**: leveringen en diensten aan
  ondernemers in andere EU-landen. Naast de btw-aangifte doe je dan de
  **opgaaf ICP**.
- **KOR (kleineondernemersregeling)**: wie onder de omzetgrens blijft en zich
  aanmeldt, rekent geen btw en doet geen btw-aangifte, maar mag ook geen
  voorbelasting aftrekken. De omzetgrens is € 20.000 per kalenderjaar
  `[te controleren]`. Of de ondernemer meedoet, staat in de bedrijfscontext of
  vraag je; neem het nooit aan.
- **Aangiftetijdvak**: meestal per kwartaal, soms per maand of per jaar, zoals
  de Belastingdienst het heeft vastgesteld. Aangifte en betaling moeten binnen
  zijn uiterlijk op de laatste dag van de maand na afloop van het tijdvak
  `[te controleren]`. Lees het tijdvak uit het boekhoudpakket of vraag het.
- **Wat een skill wel doet**: per tijdvak de geboekte omzet en btw per tarief,
  de verlegde en intracommunautaire bedragen en de voorbelasting uit de
  administratie halen; ontbrekende of twijfelachtige boekingen aanwijzen
  (inkoopfactuur zonder btw-bedrag, verkoop zonder tarief, buitenlandse klant
  zonder btw-nummer); een overzicht klaarzetten voor de aangifte.

## Facturen

**Btw-factuurvereisten.** Een factuur bevat onder meer: factuurdatum, een
uniek opvolgend factuurnummer, naam en adres van leverancier en afnemer, het
btw-identificatienummer van de leverancier, een omschrijving en de datum van
de levering of dienst, het bedrag exclusief btw, het btw-tarief en het
btw-bedrag. In bijzondere gevallen gelden extra vermeldingen (zoals "btw
verlegd"). Laat de volledige lijst controleren `[te controleren]`.

**Ook verplicht vanuit de KvK.** Het **KvK-nummer** hoort op facturen en
andere zakelijke stukken vanuit de regels van het Handelsregister, niet vanuit
de btw `[te controleren]`. Een ontbrekend KvK-nummer is een aandachtspunt voor
de afzender, geen reden om aan de aftrek van voorbelasting te twijfelen.

- **KvK-nummer**: 8 cijfers. **Btw-identificatienummer**: begint met `NL`.
  Vul ze nooit zelf in; lees ze uit de bedrijfscontext of het boekhoudpakket.
- **Bewaarplicht**: de administratie (facturen, bonnen, bankafschriften) moet
  in de regel 7 jaar worden bewaard, voor gegevens over onroerende zaken 10
  jaar.

## Inkomstenbelasting en vennootschapsbelasting

- **Inkomstenbelasting (IB)** geldt voor de eenmanszaak en de vof: de winst
  valt in de aangifte van de ondernemer zelf. Ondernemersaftrekken
  (zoals de zelfstandigenaftrek) hangen onder meer af van het
  **urencriterium** (1.225 uur per jaar aan de onderneming `[te controleren]`).
- **Vennootschapsbelasting (VPB)** geldt voor de bv. De directeur-grootaandeelhouder
  heeft daarnaast eigen regels (zoals een gebruikelijk loon).
- **Wat een skill wel doet**: de boeken over het jaar afsluiten, een
  jaaroverzicht en een lijst met open vragen voor de accountant maken. Geen
  aanslag, voorlopige aanslag of aftrekpost uitrekenen.

## Loon en personeel

- **Loonheffingen** (loonbelasting, premies volksverzekeringen,
  werknemersverzekeringen en de inkomensafhankelijke bijdrage Zvw) lopen via de
  **loonaangifte**, meestal per maand, gedaan door de salarisadministratie
  (een salarispakket zoals Loket of Nmbrs, of de accountant).
- **Wat een skill wel doet**: uren, verlof, wijzigingen en nieuwe of
  vertrekkende medewerkers verzamelen en klaarzetten voor wie de
  salarisadministratie doet, en laten zien of er genoeg geld is voor de
  loonrun. **Geen loon, nettoloon of heffing berekenen.**
- **Werving**: een aanbiedingsbrief of arbeidsovereenkomst naar Nederlands
  recht (cao, proeftijd, opzegtermijn, loondoorbetaling bij ziekte) is
  maatwerk. Een skill maakt een concept met de gegevens van de ondernemer en
  markeert het als te controleren door een jurist of HR-adviseur.

## Betalingstermijnen, herinneren en aanmanen

- **Betalingstermijn tussen bedrijven**: wat in de overeenkomst of de
  algemene voorwaarden staat. Zonder afspraak geldt een wettelijke termijn van
  30 dagen; voor afgesproken termijnen tussen bedrijven gelden wettelijke
  grenzen `[te controleren]`.
- **Consumenten: de 14-dagenbrief.** Voordat buitengerechtelijke
  incassokosten bij een consument mogen worden gerekend, moet de consument een
  aanmaning krijgen met een termijn van 14 dagen om alsnog te betalen, met de
  gevolgen van niet-betalen erin (de zogeheten 14-dagenbrief op grond van de
  Wet incassokosten, WIK). De hoogte van de incassokosten volgt een wettelijke
  staffel `[te controleren]`.
- **Rente**: bij consumenten de **wettelijke rente**, tussen bedrijven de
  **wettelijke handelsrente**. De percentages worden periodiek vastgesteld;
  noem geen percentage, verwijs naar het actuele percentage `[te controleren]`.
- **Wat een skill wel doet**: openstaande posten op leeftijd zetten,
  herinneringen in de toon van de ondernemer klaarzetten, bij consumenten de
  14-dagenbrief als aparte stap voorstellen, en nooit zelf versturen zonder
  goedkeuring. Incasso of een gerechtelijke stap is een beslissing van de
  ondernemer, met advies.

## Algemene voorwaarden en contracten

- Algemene voorwaarden gelden alleen als ze goed zijn overeengekomen en
  ter hand gesteld. Een skill verwijst naar de voorwaarden van de ondernemer,
  citeert ze letterlijk en schrijft geen juridische tekst als vaststaand.
- `contract-review` wijst risico's en afwijkingen aan en geeft vragen voor een
  jurist mee; het is geen juridisch oordeel.

## Privacy (AVG)

- Persoonsgegevens vallen onder de **AVG**. Kern voor de plugin: alleen
  gebruiken wat nodig is, niets overnemen wat niet nodig is
  (`shared/personal-data.md`).
- Voor het bedrijf zelf horen daarbij onder meer een verwerkingsregister,
  verwerkersovereenkomsten met leveranciers die persoonsgegevens verwerken, en
  het melden van datalekken bij de Autoriteit Persoonsgegevens (binnen 72 uur
  na ontdekking als het lek een risico vormt). Een skill kan hierop wijzen,
  niet beoordelen of het bedrijf voldoet.

## Subsidies en aanbestedingen

- **Subsidies**: de Rijksdienst voor Ondernemend Nederland (**RVO**) voert
  landelijke regelingen uit, zoals de **WBSO** (voor speur- en
  ontwikkelingswerk) en de **MIT** (mkb-innovatie). Daarnaast hebben
  provincies, gemeenten en de EU eigen regelingen. Voorwaarden, budgetten en
  deadlines wisselen: haal ze altijd van de actuele pagina van de regeling en
  noem de bron.
- **Aanbestedingen**: overheidsopdrachten staan op **TenderNed**. Volg het
  indienformat en de termijnen uit de aanbestedingsstukken zelf.

## Consumentenkoop

Geldt als het bedrijf aan consumenten verkoopt. Geen juridisch advies; laat
twijfelgevallen beoordelen.

- **Herroepingsrecht**: bij koop op afstand (webwinkel, telefoon, mail) mag
  een consument de koop in de regel binnen een bedenktijd zonder opgaaf van
  reden ontbinden. Termijn, uitzonderingen en wie de retourkosten draagt
  `[te controleren]`.
- **Wettelijke garantie (conformiteit)**: een product moet doen wat de
  consument redelijkerwijs mag verwachten, ook na afloop van een fabrieks- of
  eigen garantie. De verkoper is het aanspreekpunt, niet de fabrikant.
- **Eerst herstel of vervanging**: bij een gebrek heeft de consument in de
  regel eerst recht op kosteloze reparatie of vervanging; terugbetaling of
  prijsverlaging komt pas daarna in beeld. Termijnen en bewijslast
  `[te controleren]`.
- **Eigen beleid**: een eigen retour- of garantiebeleid mag de wettelijke
  rechten van de consument niet beperken. Lijkt een antwoord daarmee in
  strijd, leg het dan aan de ondernemer voor.

## Reviews en reputatie

Naast Google zijn in Nederland ook **Kiyoh** en **Trustpilot** gangbaar. Een
reactie op een review is een openbaar bericht: altijd eerst goedkeuring.
