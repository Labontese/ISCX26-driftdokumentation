# Policy för driftdokumentation, Hopp & Studs AB (enkel version)

> Sammanfattning. [Den fullständiga policyn](policy-driftdokumentation.md) gäller om något skiljer sig.

**Ägare:** Robin Studs, IT-ansvarig. **Beslutas av:** Lisa, ledningen. **Datum:** 2026-12-14 (utkast)

## 1. Syfte

En tekniker som inte har arbetat med systemet ska kunna driva, felsöka och återställa det med hjälp av dokumentationen, utan att fråga den som byggde det.

Policyn gäller alla servrar, nätverk och nätverkstjänster, och både anställda och konsulter.

**Det här ska dokumenteras för varje system:**

- vad det gör och vad som händer om det stannar
- adresser, portar och brandväggsregler
- versioner och inställningar, och varför de valdes
- hur man kontrollerar, ändrar och felsöker det
- hur man återställer det
- kända risker
- vem som äger det och vem man kontaktar

## 2. Struktur och versionshantering

- Dokumentationen skrivs i **Markdown** och ligger i ett **privat Git-repo**. Bara den versionen gäller.
- Varje system har en egen mapp. Ett litet system får ha en enda fil.
- **Namn:** små bokstäver, bindestreck i stället för mellanslag och inga å, ä eller ö. Datum skrivs ÅÅÅÅ-MM-DD. Exempel: `srv-dns-01/drift.md` och `overlamningar/2026-12-14-srv-dns-01.md`.
- En ändring lämnas in som en **pull request** och godkänns av en annan person.
- Dokumentationen uppdateras **samma arbetsdag** som systemet ändras. Vid en akut störning gäller senast nästa arbetsdag.
- Varje ändring har en beskrivning av hur den ångras.
- Systemägaren går igenom dokumentationen **var sjätte månad**.
- En kopia sparas varje dag utanför det egna nätet.

## 3. Säkerhet och behörighet

**Skriv aldrig lösenord eller nycklar i dokumentationen. Skriv bara var de finns.**

| Hemlighet | Förvaras |
|---|---|
| Lösenord | I lösenordshanteraren |
| Privat SSH-nyckel | Bara hos personen som äger den |
| TSIG-nyckel | I en skyddad fil på servern, med kopia i lösenordshanteraren |

- Var och en får bara den åtkomst som arbetet kräver.
- När någon slutar tas åtkomsten bort samma dag, och delade lösenord byts.
- Hamnar en hemlighet i Git ska den **bytas direkt**. Det räcker inte att ta bort raden, eftersom historiken finns kvar.

## 4. Checklista vid överlämning

- [ ] **Tekniken fungerar** och är testad från en klient
- [ ] **Dokumentationen är provad** av någon i det nya teamet, utan hjälp
- [ ] **Återställningen är testad** från en backup
- [ ] **Åtkomsten är flyttad** och delade hemligheter är bytta, eller har ett datum då det ska ske
- [ ] **Genomgången är gjord**, med kända fel, risker och kontaktpersoner

| | Namn | Datum | Signatur |
|---|---|---|---|
| Lämnar över | | | |
| Tar emot | | | |

Ansvaret går över först när alla fem punkter är klara och båda har signerat. Det lämnande teamet svarar sedan på frågor i tio arbetsdagar.
