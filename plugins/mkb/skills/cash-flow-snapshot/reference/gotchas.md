> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Valkuilen bij de kasprognose

Bekende randgevallen en manieren waarop koppelingen misgaan.

---

## 1. De ouderdomsanalyse van debiteuren bevat al betaalde facturen

**Fout:** volledig betaalde facturen uit de ouderdomsanalyse meenemen maakt de
verwachte ontvangsten te hoog. Sommige boekhoudpakketten tonen facturen met
een openstaand bedrag van € 0 nog in een export van de ouderdomsanalyse.

**Goed:** filter de debiteurenregels op een openstaand bedrag groter dan nul
(bijvoorbeeld `balance_due > 0`; de veldnaam verschilt per pakket) voordat je
ontvangsten berekent. Geeft de koppeling geen openstaand bedrag, trek dan
bekende uitbetalingen van PayPal of Stripe af van het factuurbedrag voordat je
hem meeneemt.

---

## 2. De uitbetalingsvertraging van PayPal verschilt per soort transactie

**Fout:** aannemen dat alle PayPal-ontvangsten binnen 1 tot 2 werkdagen
worden uitbetaald. PayPal houdt geld anders vast bij geschillen, nieuwe
verkopers en grote transacties; een vaste aanname geeft een te zeker beeld van
wanneer het geld binnenkomt.

**Goed:** bereken de vertraging uit de echte paren `transaction_date` en
`completed_date` in de transactiegeschiedenis van PayPal. Gebruik het berekende
gemiddelde en de standaardafwijking per klant of soort transactie.

---

## 3. Kolomnamen in CSV-exports verschillen per boekhoudpakket

**Fout:** exacte kolomnamen eisen zoals "Datum", "Bedrag", "Soort". Elk pakket
en elke bank exporteert met eigen namen ("Boekdatum", "Transactiedatum",
"Bedrag (EUR)", "Af/Bij", "Debet" en "Credit" als aparte kolommen). Starre
verwerking faalt zonder melding.

**Goed:** koppel kolomkoppen op gelijkenis (datum, boekdatum, transactiedatum;
bedrag, debet/credit, af/bij; soort, categorie, rekeningsoort). Let op
Nederlandse getallen met een komma als decimaalteken. Toon de kopregel aan de
ondernemer en laat de koppeling bevestigen voordat je rekent: één vraag is
beter dan een prognose die stilletjes fout is.

---

## 4. Vaste lasten verstopt in losse inkoopfacturen

**Fout:** alleen regels meenemen die in het boekhoudpakket als "terugkerend"
zijn gemarkeerd. Veel mkb-bedrijven markeren vaste lasten niet consequent; de
huur kan elke maand als losse inkoopfactuur binnenkomen.

**Goed:** zoek naar crediteurenposten die 3 of meer maanden achter elkaar
voorkomen bij dezelfde leverancier met een vergelijkbaar bedrag (±10%).
Behandel die als terugkerende vaste lasten in de prognose. Laat de lijst aan de
ondernemer zien: "Deze behandel ik als vaste maandlasten; klopt dat?"

---

## 5. De formule voor de bandbreedte breekt als de gemiddelde vertraging nul is

**Fout:** de standaardafwijking delen door een gemiddelde vertraging van 0
(bijvoorbeeld bij pinbetalingen aan de kassa) geeft een deling door nul of een
oneindige bandbreedte.

**Goed:** is de gemiddelde vertraging 1 dag of minder, zet band_pct dan op 5%
(weinig spreiding, vrijwel directe uitbetaling). Probeer de deling niet.
