# Policy för driftdokumentation och överlämning

| | |
|---|---|
| Organisation | Hopp & Studs AB |
| Version | 0.2 (utkast) |
| Datum | 2026-12-14 |
| Policyägare | Robin Studs, IT-ansvarig |
| Beslutas av | Lisa, ledningen |
| Nästa översyn | 2027-12-14, eller tidigare vid större förändringar |

## 1. Syfte

Policyn ska se till att Hopp & Studs AB kan driva, felsöka och återställa sina IT-system även när den som byggde dem inte är på plats.

Målet är att en tekniker som inte har arbetat med systemet ska kunna ta över det med hjälp av dokumentationen, utan att behöva fråga den som byggde det.

Policyn gäller alla servrar, nätverk och nätverkstjänster, till exempel DNS och DHCP. Den gäller både egen personal och inhyrda konsulter.

### Det här ska dokumenteras för varje system

| Del | Frågan den svarar på |
|---|---|
| Översikt | Vad gör systemet, vem använder det och vad slutar fungera om det stannar? |
| Nätverk | Vilka IP-adresser, VLAN och portar används, och vilka brandväggsregler gäller? |
| Versioner | Vilka versioner av operativsystem och program körs, och hur länge får de säkerhetsuppdateringar? |
| Konfiguration | Vilka inställningar är gjorda, var ligger filerna och varför valdes de? |
| Driftrutiner | Hur startar, stoppar, uppdaterar och kontrollerar man systemet? |
| Backup och återställning | Vad kopieras, hur återställer man det, hur mycket data får högst gå förlorad (RPO) och hur lång tid får det ta (RTO)? |
| Felsökning | Vilka fel är kända och hur löses de? |
| Kända risker | Vad är inte löst, och vem ansvarar för att lösa det? |
| Ansvar | Vem äger systemet och vem kontaktas vid fel? |

## 2. Struktur, format och versionshantering

**Plats.** Dokumentationen skrivs i Markdown och lagras i ett privat Git-repo. Repot är den enda gällande källan. Kopior i mejl, chatt eller på egna datorer gäller inte.

**Varför Git?** Varje ändring visar vem som ändrade vad och när, och det går att gå tillbaka till en tidigare version.

**Kopia utanför det egna nätet.** En kopia av repot sparas varje dag på en plats som går att nå även när företagets nät ligger nere. Annars kan instruktionen för att laga nätet vara oåtkomlig just när den behövs.

**Mappar.** Varje system har en egen mapp med samma filer:

```text
driftdokumentation/
├── README.md                  (innehåll och kontaktuppgifter)
├── ip-plan.md
├── srv-dns-01/
│   ├── oversikt.md
│   ├── konfiguration.md
│   ├── drift.md
│   └── aterstallning.md
└── overlamningar/
    └── 2026-12-14-srv-dns-01.md
```

Ett litet system får samlas i en enda fil, om den har samma rubriker. Se [exemplet](driftdokumentation-exempel.md).

**Namn.** Små bokstäver, bindestreck i stället för mellanslag och inga å, ä eller ö. Datum skrivs ÅÅÅÅ-MM-DD. Skriv inte versionsnummer i filnamnet, eftersom Git håller reda på versionerna.

**Ändringar.**

1. Ändringen görs i en egen gren och lämnas in som en pull request.
2. En annan person granskar den innan den slås ihop med `main`.
3. Ändras ett system ska dokumentationen uppdateras samma arbetsdag. Arbetet räknas inte som klart förrän det är gjort.
4. Vid en akut störning får systemet åtgärdas först. Dokumentationen uppdateras då senast nästa arbetsdag.

**Ångra.** Varje ändring i drift ska ha en beskrivning av hur den backas, innan den görs.

**Översyn.** Systemägaren går igenom dokumentationen minst var sjätte månad och skriver datum och namn i `oversikt.md`.

## 3. Säkerhet och behörighet

**Klassning.** Varje dokument märks med en av nivåerna:

| Nivå | Exempel | Får finnas i Git-repot |
|---|---|---|
| Intern | Driftrutiner, IP-plan, versioner, brandväggsregler, konfiguration utan nycklar och risker som ledningen har godkänt | Ja |
| Skyddad | Säkerhetshål som går att utnyttja och inte är åtgärdade, resultat från säkerhetstester | Nej, bara i en egen mapp med begränsad åtkomst |
| Hemlig | Lösenord, privata nycklar, TSIG-nycklar | Aldrig, bara enligt tabellen nedan |

**Hemligheter får aldrig stå i dokumentationen.** Det gäller lösenord, privata SSH-nycklar, TSIG-nycklar, API-nycklar och återställningskoder. De får inte heller finnas i skärmbilder, loggar eller kopierade konfigurationsfiler.

| Hemlighet | Var den förvaras | Vad som får stå i dokumentationen |
|---|---|---|
| Lösenord | Företagets lösenordshanterare | Namnet på posten i lösenordshanteraren |
| Privat SSH-nyckel | Bara hos personen som äger den, skyddad med lösenfras | Vem som har åtkomst och den publika nyckelns fingeravtryck |
| TSIG-nyckel | I en egen fil på servern som bara root och DNS-tjänsten kan läsa, med kopia i lösenordshanteraren | Nyckelns namn och filens sökväg |

**Byte.** TSIG-nycklar och delade lösenord byts minst en gång per år, och alltid när någon med åtkomst slutar.

**Behörighet.** Var och en får bara den åtkomst som arbetet kräver. Konton är personliga och tvåstegsverifiering är ett krav.

| Roll | Läsa | Föreslå ändring | Godkänna ändring |
|---|---|---|---|
| Ledning | Ja | Nej | Nej |
| IT-personal | Ja | Ja | Ja, men inte sina egna |
| Inhyrd konsult | Bara system i uppdraget | Ja | Nej |

Konsulter får därför ett eget repo för de system som ingår i uppdraget, eftersom läsrätt i Git gäller hela repot.

**När någon slutar** tas åtkomsten bort samma dag. Delade lösenord och nycklar som personen har haft tillgång till byts.

**Om en hemlighet hamnar i Git** ska den bytas direkt och händelsen rapporteras till IT-ansvarig. Det räcker inte att ta bort raden, eftersom den finns kvar i historiken.

**Nödåtkomst.** Två utsedda personer kan komma åt lösenordshanteraren om IT-ansvarig inte går att nå. Varje användning skrivs upp och följs upp.

## 4. Rutin och checklista för driftöverlämning

1. **Förbered.** Det lämnande teamet uppdaterar dokumentationen.
2. **Prova.** Det mottagande teamet följer dokumentationen på egen hand. Allt som är oklart skrivs ner och rättas.
3. **Gå igenom.** Teamen har ett möte där systemet visas och frågor besvaras.
4. **Signera.** Ansvaret går över när alla fem punkter är klara och båda parter har signerat.
5. **Följ upp.** Det lämnande teamet svarar på frågor i tio arbetsdagar efter signeringen. Svaren skrivs in i dokumentationen.

### Checklista

System: ______________________  Datum: ______________

- [ ] **Tekniken är verifierad.** Tjänsterna är igång och har testats från en klient. Testresultaten är sparade.
- [ ] **Dokumentationen är provad.** Någon i det mottagande teamet har utfört en driftuppgift enbart med hjälp av den.
- [ ] **Återställningen är testad.** En backup har återställts och resultatet är kontrollerat.
- [ ] **Åtkomsten är flyttad.** Det mottagande teamet har fungerande behörigheter. Det lämnande teamets är borttagna och delade hemligheter är bytta, eller har ett datum då det ska ske.
- [ ] **Genomgången är gjord.** Kända fel och kvarvarande risker är genomgångna, och det är klart vem som kontaktas vid fel.

| | Namn | Datum | Signatur |
|---|---|---|---|
| Lämnande team | | | |
| Mottagande team | | | |

Den signerade checklistan sparas i mappen `overlamningar`. Saknas en punkt ligger ansvaret kvar hos det lämnande teamet.

## Uppföljning

IT-ansvarig gör ett stickprov varje kvartal: ett system väljs ut och en tekniker utför en uppgift med bara dokumentationen som hjälp. Resultatet rapporteras till ledningen.

| Mått | Mål |
|---|---|
| System med granskad dokumentation de senaste sex månaderna | 100 % |
| Återställningsprov som gjorts i tid | 100 % |
| Ändringar i drift som har en godkänd pull request, akuta störningar undantagna | 100 % |

## Ansvar

| Roll | Ansvar |
|---|---|
| Ledningen | Beslutar om policyn och ser till att det finns tid att följa den |
| IT-ansvarig | Äger policyn och följer upp att den följs |
| Systemägare | Håller dokumentationen för sitt system aktuell |
| All IT-personal och konsulter | Följer policyn och rapporterar fel i dokumentationen |

Undantag från policyn godkänns skriftligt av IT-ansvarig och har alltid ett slutdatum.
