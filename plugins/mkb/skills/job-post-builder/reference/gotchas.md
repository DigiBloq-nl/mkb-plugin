> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen

## 1. Inlogstatus van DocuSign

✗ **Fout:** Claude gaat naar `https://app.docusign.com` en probeert meteen de
aanbiedingsbrief te uploaden zonder te kijken of de ondernemer is ingelogd.

✓ **Goed:** kijk direct na het openen van DocuSign of er een inlogscherm is. Verschijnt er
een, wacht dan en vraag de ondernemer in te loggen, en ga pas verder na bevestiging.

**Waarom het telt:** DocuSign stuurt niet-ingelogde sessies stilletjes door. Sla je de
controle over, dan probeert de automatisering te klikken op onderdelen die er niet zijn en
loopt hij halverwege vast zonder duidelijke fout.

---

## 2. Gegevens van de kandidaat ontbreken als de browser opengaat

✗ **Fout:** Claude komt bij fase 6, opent DocuSign in Chrome en vraagt dan midden in de
route: "Wat is het mailadres van de kandidaat?"

✓ **Goed:** koos de ondernemer in fase 1 voor DocuSign, verzamel dan vóór fase 6 de
volledige naam en het mailadres van de kandidaat, in fase 1 of aan het eind van fase 5.
Begin nooit aan de browserroute zonder beide.

**Waarom het telt:** een open browsersessie onderbreken voor ontbrekende gegevens
verstoort de automatisering en verwart de ondernemer.

---

## 3. Opnieuw vragen wat de ondernemer al gaf

✗ **Fout:** de ondernemer zegt "we zoeken een ervaren projectleider, volledig thuis,
€ 4.500 tot € 5.200 bruto per maand", en fase 1 vraagt toch naar functienaam, werkplek en
salaris.

✓ **Goed:** haal functienaam, werkplek en salaris uit het bericht, bevestig ze in één zin,
en vraag alleen naar wat echt ontbreekt.

**Waarom het telt:** de skill vraagt uitdrukkelijk om één gerichte vraag in plaats van een
lang formulier. Overbodige vragen kosten vertrouwen en vertragen het werk.

---

## 4. De bestaande opmaak van de ondernemer stilletjes uitbreiden

✗ **Fout:** de ondernemer heeft een vacature met 3 onderdelen. Claude maakt een vacature
met 7 onderdelen op basis van `job-post-structure.md` zonder het te vragen.

✓ **Goed:** leg de bestaande opmaak naast de referentie, stel vast welke onderdelen
ontbreken, en stel één vraag: "Je bestaande vacature heeft X en Y; zal ik Z toevoegen, of
houden we je huidige opmaak aan?"

**Waarom het telt:** de opmaak van de ondernemer is leidend. Ongevraagd overschrijven kan
botsen met interne afspraken die de ondernemer niet noemde.

---

## 5. Salaris of arbeidsvoorwaarden verzinnen

✗ **Fout:** er is geen salaris gegeven, dus Claude schrijft "€ 3.200 tot € 3.800, afhankelijk
van ervaring" in de vacature of de aanbiedingsbrief, of vult zelf een proeftijd of
opzegtermijn in.

✓ **Goed:** is er geen salaris gegeven, laat het onderdeel dan helemaal uit de vacature. In de
aanbiedingsbrief zet je `<SALARIS: bevestigen>` als invulveld. Proeftijd, opzegtermijn,
cao en pensioen blijven invulvelden tot de ondernemer ze heeft laten controleren.

**Waarom het telt:** verzonnen salarissen en voorwaarden leveren juridische en
personeelsrisico's op. De skill zegt het uitdrukkelijk: verzin geen bedrag.

---

## 6. Een vacature die onbedoeld onderscheid maakt

✗ **Fout:** "Wij zoeken een jonge, enthousiaste monteur (m) met Nederlands als moedertaal."

✓ **Goed:** "Wij zoeken een enthousiaste servicemonteur (m/v/x) die vlot in het Nederlands
met klanten communiceert."

**Waarom het telt:** leeftijd, geslacht en afkomst zijn beschermde kenmerken. Een
vacature met zulke formuleringen kan leiden tot een klacht bij het College voor de
Rechten van de Mens, en ze schrikt goede kandidaten af. Het werk bepaalt de eis, niet het
beeld van de vorige medewerker.
