# Överlämning: labb-dhcp-srv

Datum: 2026-12-14

| Punkt | Status | Underlag |
|---|---|---|
| Tekniken är verifierad | Klar | Se testresultat nedan |
| Dokumentationen är provad av mottagande team | **Inte gjord** | Låt någon lägga till ett DNS-namn med hjälp av `drift.md` |
| Återställningen är testad | Klar, med en begränsning | Se `aterstallning.md`. Klient mot återställd server är inte testad |
| Åtkomsten är flyttad | **Inte gjord** | Mottagande team behöver egna SSH-nycklar |
| Genomgången är gjord | **Inte gjord** | Görs på hand-over-mötet. Ta upp kända brister i `oversikt.md` |

Ansvaret ligger kvar hos det lämnande teamet tills alla punkter är klara.

## Testresultat

Från `labb-dhcp-klient`:

```text
enp0s8           UP             192.168.50.20/24 metric 500
PING cloud.skamtochsido.intern (192.168.50.20) 56(84) bytes of data.
2 packets transmitted, 2 received, 0% packet loss
```

Klienten har fått sin reserverade adress av DHCP, och namnet `cloud` har översatts av DNS.

## Signaturer

| | Namn | Datum | Signatur |
|---|---|---|---|
| Lämnande team | | | |
| Mottagande team | | | |
