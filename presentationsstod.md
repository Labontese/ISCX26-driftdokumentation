# Stöd till hand-over-mötet (cirka 10 minuter)

## Upplägg

| Tid | Vem | Innehåll |
|---|---|---|
| 1 min | Person 1 | Varför: "Om den som byggde systemet är borta i morgon ska ni ändå kunna driva det." |
| 2 min | Person 2 | Var dokumentationen finns och hur den ändras |
| 2 min | Person 3 | Hur hemligheter skyddas |
| 2 min | Person 4 | Checklistan, med DNS-servern som exempel |
| 3 min | Alla | Frågor |

Tala till Lisa först och ta detaljerna med IT-personalen efteråt.

Visa [nätöversikten](bilder/natoversikt.png) när person 4 börjar. Säg till Lisa: "De tre rutorna är tre rum, och brandväggen är den enda dörren mellan dem." Spara [brandväggsreglerna](bilder/brandvaggsregler.png) till frågorna från IT-personalen.

## Ord att förklara för Lisa

| Ord | Enkel förklaring |
|---|---|
| Git | Ett arkiv som minns varje ändring, vem som gjorde den och när |
| Pull request | Ett ändringsförslag som en kollega måste godkänna |
| Lösenordshanterare | Ett låst digitalt valv för lösenord |
| DHCP | Delar ut adresser så att datorerna kan vara på nätet |
| DNS | Nätets telefonbok, översätter namn till adresser |
| SSH-nyckel | En digital nyckel som släpper in en person på en server |
| RPO | Hur mycket arbete vi högst får förlora, till exempel en dag |
| RTO | Hur länge något högst får vara nere |
| Brandvägg | Vakten i dörren, som bara släpper igenom det som står på listan |
| VLAN | Ett eget avskilt rum i nätverket |
| TSIG-nyckel | En delad hemlighet som DNS-servrar använder för att veta att de pratar med rätt server |

## Frågor från Lisa

**Vad händer om vår IT-ansvarige blir sjuk i morgon?**
En annan tekniker följer dokumentationen, och två utsedda personer har nödåtkomst till lösenorden.

**Vad händer om hela nätet ligger nere, kommer ni åt instruktionerna då?**
Ja, en kopia sparas varje dag utanför det egna nätet.

**Vad kostar det här oss?**
Mest arbetstid. Ett avbrott blir däremot längre om ingen vet hur systemet är byggt.

**Hur vet jag att policyn följs?**
IT-ansvarig följer upp den. Varje ändring och granskning syns i Git, och överlämningar signeras.

**Kan någon som slutat fortfarande komma in?**
Nej, åtkomsten tas bort samma dag och delade lösenord byts.

## Frågor från IT-personalen

**Varför Git och inte en wiki?**
Vi får granskning före ändring och full historik. En wiki är enklare att redigera, men där blir granskningen lätt frivillig.

**Vad gör vi vid en akut störning klockan tre på natten?**
Åtgärda först. Dokumentera senast nästa arbetsdag.

**Någon har råkat lägga in ett lösenord i Git. Vad gör vi?**
Byt lösenordet direkt och rapportera till IT-ansvarig. Att radera raden räcker inte, eftersom historiken finns kvar.

**Kan vi lägga in hela `named.conf` i dokumentationen?**
Bara om den inte innehåller någon nyckel. Lägg TSIG-nyckeln i en egen fil och läs in den med `include`.

**Hur vet vi att dokumentationen stämmer?**
Ni provar den själva före överlämningen, och systemägaren går igenom den var sjätte månad.

**Vad gäller om en punkt i checklistan inte är klar?**
Då ligger ansvaret kvar hos det lämnande teamet.

## Beslut gruppen behöver ta

- Är var sjätte månad rätt intervall för översyn?
- Är "samma arbetsdag" ett rimligt krav?
- Vilka roller finns på Hopp & Studs AB?
- Vem presenterar vad?
