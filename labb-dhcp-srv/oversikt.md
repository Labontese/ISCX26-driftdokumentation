# labb-dhcp-srv: översikt

| | |
|---|---|
| Uppgift | Delar ut IP-adresser (DHCP) och översätter namn till adresser (DNS) på labbnätet |
| Används av | Alla klienter på `192.168.50.0/24` |
| Miljö | Labb, virtuell maskin i VirtualBox |
| Operativsystem | Ubuntu 26.04.1 LTS |
| Systemägare | Daniel Gustafsson |
| Kontakt vid fel | Daniel Gustafsson |
| Senast granskad | Inte granskad av någon annan än den som byggde servern |

## Vad händer om servern stannar?

- **DHCP:** nya klienter får ingen adress. Klienter som redan har en adress behåller den tills lånet går ut, efter högst 10 minuter om de använder standardtiden.
- **DNS:** namn som `cloud.skamtochsido.intern` slutar fungera. Det går fortfarande att nå maskiner med IP-adress.

## Nätverk

| Kort | Adress | Används till |
|---|---|---|
| `enp0s3` | Får adress automatiskt av VirtualBox (NAT) | Internet och uppdateringar |
| `enp0s8` | `192.168.50.10/24`, fast | Labbnätet `dhcp-labb` |

| Adress | Används av |
|---|---|
| `192.168.50.1` | Reserverad för gateway. Ingen maskin har adressen i labben |
| `192.168.50.10` | `labb-dhcp-srv` |
| `192.168.50.20` | `labb-dhcp-klient`, reserverad i DHCP. Har namnet `cloud` i DNS |
| `192.168.50.100` till `.200` | Delas ut av DHCP |

| Tjänst | Program | Port |
|---|---|---|
| DHCP | Kea 3.0.3 (`kea-dhcp4-server`) | 67/udp |
| DNS | BIND 9.20 (`named`) | 53/udp och 53/tcp |
| Fjärrinloggning | OpenSSH | 22/tcp |

## Kända brister

| Brist | Följd | Förslag |
|---|---|---|
| Brandväggen är avstängd | Alla portar kan nås från labbnätet | Slå på `ufw` och öppna bara 22, 53 och 67 |
| Nginx körs på port 80 men används inte | En onödig tjänst är igång | Stäng av den |
| Det finns bara en DHCP- och DNS-server | Båda tjänsterna försvinner om servern stannar | Godtagbart i labb. I drift behövs en till |
| Gatewayen `192.168.50.1` finns inte | Labbnätet har ingen egen väg ut | Godtagbart i labb |
