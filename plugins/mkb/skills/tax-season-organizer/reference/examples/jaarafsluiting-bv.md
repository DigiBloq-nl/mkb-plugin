> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0). Was `year-end-1099.md`.

# Uitgewerkt voorbeeld: jaarafsluiting voor de vennootschapsbelasting

**Situatie (fictief):** Mark is dga van een bv met een online marketingbureau. Hij vraagt:
"De boeken over 2026 zijn dicht. Wat heeft de accountant nodig voor de VPB, en kun je ook een
lijst maken van de freelancers die ik heb betaald?"

---

## Stap 1: Betalingen aan derden ophalen

**Boekhoudpakket** (betaalde inkoopfacturen 1 januari tot en met 31 december 2026):

| Relatie | Totaal betaald | KvK-nummer | Btw-nummer |
|---|---|---|---|
| Jet Visser Tekst | € 8.400 | aanwezig | aanwezig |
| Webbureau Noordkaap B.V. | € 15.200 | aanwezig | aanwezig |
| B. Nguyen | € 550 | ontbreekt | ontbreekt |
| Pakketdienst (verzendkosten) | € 320 | aanwezig | aanwezig |

**PayPal** (verstuurde zakelijke betalingen, 2026):

| Ontvanger | Totaal | Opmerking |
|---|---|---|
| Jet Visser | € 1.200 | Waarschijnlijk dezelfde als Jet Visser Tekst |
| Studio Mik | € 2.100 | Niet in het boekhoudpakket |
| B. Nguyen | € 480 | |

**Stripe:** niet gekoppeld, overgeslagen.

---

## Stap 2: Optellen en dubbelen melden

| Relatie | Boekhoudpakket | PayPal | Totaal | Opmerking |
|---|---|---|---|---|
| Webbureau Noordkaap B.V. | € 15.200 | | **€ 15.200** | |
| Jet Visser Tekst / Jet Visser | € 8.400 | € 1.200 | **€ 9.600** | Mogelijk dezelfde relatie; niet samengevoegd tot bevestiging |
| Studio Mik | | € 2.100 | **€ 2.100** | Alleen in PayPal; gegevens onbekend |
| B. Nguyen | € 550 | € 480 | **€ 1.030** | KvK- en btw-nummer ontbreken |
| Pakketdienst | € 320 | | € 320 | Verzendkosten, geen dienst van een opdrachtnemer; wel vermeld |

---

## Stap 3: Jaarafsluiting bv

- Resultaat volgens de administratie 2026: € 112.000 vóór belasting
- Rekening-courant dga: begin € 4.000, eind € 18.500 (opgelopen door privé-uitgaven via de
  zakelijke rekening)
- Loon dga in de salarisadministratie: aanwezig, twaalf maanden
- Dividend 2026: geen uitkering geboekt
- Voorlopige aanslag VPB 2026: volgens de bank € 14.000 betaald

---

## Stap 4: Uitvoer voor Mark

```
## Jaarafsluiting 2026, Bureau Mark B.V. (fictief)
Opgesteld 20-01-2027 · Voorbereid ter controle door je accountant · Geen fiscaal advies

### Resultaat en afsluitposten
- Resultaat vóór belasting volgens de administratie: € 112.000
- Rekening-courant dga opgelopen van € 4.000 naar € 18.500: vraag voor de accountant
- Loon dga staat in de salarisadministratie; de hoogte beoordeelt je accountant
- Voorlopige aanslag VPB 2026: € 14.000 betaald volgens de bank. Lever de aanslag mee.
- Jaarrekening deponeren bij de KvK: termijn en vorm [te controleren] met je accountant

### Betalingen aan derden 2026
- Relaties: 5 · totaal € 28.250
- KvK- of btw-nummer ontbreekt: 2 (Studio Mik, B. Nguyen)
- Mogelijke dubbele: 1 (Jet Visser Tekst / Jet Visser)

| Relatie | Totaal | Bronnen | KvK | Btw | Opmerking |
|---|---|---|---|---|---|
| Webbureau Noordkaap B.V. | € 15.200 | pakket | aanwezig | aanwezig | |
| Jet Visser Tekst / Jet Visser | € 9.600 | pakket + PayPal | aanwezig | aanwezig | Bevestig dat dit één relatie is |
| Studio Mik | € 2.100 | PayPal | onbekend | onbekend | Volledige naam en nummers opvragen |
| B. Nguyen | € 1.030 | pakket + PayPal | ontbreekt | ontbreekt | Nummers opvragen |
| Pakketdienst | € 320 | pakket | aanwezig | aanwezig | Verzendkosten |

### Ontbrekende gegevens
1. **Studio Mik**: € 2.100 via PayPal. Volledige naam, KvK- en btw-nummer opvragen.
2. **B. Nguyen**: € 1.030. KvK- en btw-nummer opvragen.

### Opmerking voor de accountant
Dit overzicht kan dienen voor de beoordeling van de opdrachtrelaties en voor een eventuele
opgaaf van betalingen aan derden; of die voor deze bv nodig is, is [te controleren].

### Vragen en volgende stappen
- [ ] Studio Mik: gegevens opvragen (Mark)
- [ ] B. Nguyen: nummers opvragen (Mark)
- [ ] Jet Visser: bevestigen dat het één relatie is (Mark)
- [ ] Rekening-courant dga: beoordelen (accountant)
- [ ] Jaarrekening en aangifte VPB 2026: planning afspreken (accountant)
```
