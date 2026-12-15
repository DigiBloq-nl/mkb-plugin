> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Opmaak van het mutatieoverzicht

Wat de ondernemer ziet voordat hij "ja" zegt, en wat daarna naar de salarisadministratie gaat.

---

## Ontwerpprincipe

De ondernemer controleert twee dingen, in deze volgorde: ziet iemands regel er verkeerd uit, en kan het bedrijf het totaal betalen. Alles op het overzicht dient een van die twee. De rest is rommel die het scannen slordiger maakt.

---

## Blok per persoon

Eén blok per persoon. Meldingen staan bij de persoon, niet verzameld onderaan waar ze worden overgeslagen.

```
Mark de Wit
  Gewone uren      32,0 u   uurloon € 34,00 (uit salarispakket)
  Overuren          0,0 u
  Verlof            8,0 u
  Ziekte            0,0 u
  MELDING  donderdag 12-03: ingeklokt 06:40, niet uitgeklokt. Uren onbekend.
           De uren hierboven bevatten die dienst niet.
```

**Als een dienst onbekende uren heeft, zeg dan wat er in het totaal ontbreekt.** Anders leest het getal als definitief en keurt de ondernemer een onvolledige regel goed.

Deze skill zet geen bruto- of nettoloon per persoon op het overzicht. Dat rekent de salarisadministratie uit.

---

## Totalenblok

```
Loonperiode     01-03 t/m 31-03
Betaaldatum     25-03

Mensen                    5
Gewone uren           742,0
Overuren               32,0
Verlof                 16,0
Ziekte                  8,0

Mutaties          1 in dienst (Dewi, 11-03), 1 loonwijziging (Luuk)
Vorige periode    uren 701,0 (+5,8%); loonkosten € 10.652 (uit de administratie)
Open meldingen             2
```

Loonkosten van deze run staan er alleen op als de salarisadministratie ze al heeft geleverd (concept-loonrun of loonjournaalpost). Noem dan de bron. **Schat nooit loonkosten of loonheffing.** Een ondernemer die zijn geld plant rond een geschat getal wordt misleid door een getal dat precies lijkt.

---

## De verschilregel

Elke verschuiving van meer dan 10% ten opzichte van de vorige periode krijgt één zin met de oorzaak.

> 41 uur meer dan vorige periode. De eerste volle weken van Dewi zijn goed voor 32 uur; de rest zijn de overuren van Mark op het storingswerk aan de Lindelaan.

Is de oorzaak niet uit de gegevens te halen, zeg dat dan in plaats van een theorie te geven.

---

## De geldregel

Met kasgegevens en bekende loonkosten:

> Op de rekening staat € 31.400. Volgens de salarisadministratie gaat er op de 25e € 10.652 af aan lonen en later de afdracht. Op de 18e staat ook een betaling van € 22.140 aan een leverancier klaar; dan blijft er € 8.608 over. Krap, maar het past.

Zonder:

> Ik heb geen actueel saldo, en de loonkosten van deze run zijn nog niet bekend. Vorige periode was het € 10.652.

---

## De goedkeuringsvraag

Het laatste op het overzicht, als totaal en datum:

> 5 mensen, 798 uur, 1 nieuwe medewerker, 1 loonwijziging, betaaldatum 25 maart, met 2 meldingen nog open. Mag dit naar de salarisadministratie?

Twee meldingen nog open betekent dat de ondernemer ervoor koos ze te laten staan. Noem het aantal toch: het is zijn laatste kans om van gedachten te veranderen voordat het overzicht een loonstrook wordt.

---

## Uitvoervormen

- **Samenvatting in de chat:** het totalenblok, de verschilregel, de geldregel, het aantal meldingen
- **XLSX-mutatieoverzicht:** één rij per persoon per soort uren, plus een tabblad met elke kloktijd, zodat de ondernemer of de salarisadministratie elke regel kan nalopen
- **Overzicht in de vorm van de salarisadministratie:** dezelfde gegevens in de volgorde en indeling die de salarisadministratie vraagt (bijvoorbeeld hun eigen urenformulier of importbestand), zodat invoeren overtypen is en geen vertalen. Vraag de ondernemer één keer naar dat formaat en onthoud het
