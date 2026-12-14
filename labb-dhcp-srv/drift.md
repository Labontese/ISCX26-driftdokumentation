# labb-dhcp-srv: drift och felsökning

## Logga in

Från datorn som kör VirtualBox:

```bash
ssh -p 2231 daniel@127.0.0.1
```

Inloggningen kräver en godkänd SSH-nyckel. Behörighet ges av systemägaren.

## Kontrollera att allt fungerar

```bash
systemctl is-active kea-dhcp4-server named
dig @192.168.50.10 cloud.skamtochsido.intern +short
sudo cat /var/lib/kea/kea-leases4.csv
```

Rätt svar är `active` två gånger och sedan `192.168.50.20`. Den sista filen visar vilka klienter som har en adress.

Räkna inte DNS som fungerande bara för att det står `active`. Tjänsten kan vara igång trots att zonfilen är trasig. Kör alltid `dig` också.

## Starta, stoppa och starta om

| Vad | DHCP | DNS |
|---|---|---|
| Starta | `sudo systemctl start kea-dhcp4-server` | `sudo systemctl start named` |
| Stoppa | `sudo systemctl stop kea-dhcp4-server` | `sudo systemctl stop named` |
| Starta om | `sudo systemctl restart kea-dhcp4-server` | `sudo systemctl restart named` |

Båda startar automatiskt när servern startar.

## Lägga till ett namn i DNS

1. Öppna `/etc/bind/zones/db.skamtochsido.intern` med `sudo nano`.
2. Lägg till en rad, till exempel `fil     IN      A       192.168.50.30`.
3. Höj siffran vid `Serial` med 1.
4. Kontrollera filen och läs in den:

```bash
sudo named-checkzone skamtochsido.intern /etc/bind/zones/db.skamtochsido.intern
sudo systemctl reload named
dig @192.168.50.10 fil.skamtochsido.intern +short
```

5. Uppdatera tabellerna i `konfiguration.md`.

## Reservera en adress i DHCP

1. Ta reda på maskinens MAC-adress med `ip link`.
2. Välj en ledig adress utanför poolen.
3. Lägg till en rad under `reservations` i `/etc/kea/kea-dhcp4.conf`. Sätt ett komma efter raden före.
4. Kontrollera och starta om:

```bash
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
```

5. Uppdatera tabellerna i `konfiguration.md` och `oversikt.md`.

## Uppdatera servern

Klienterna kan tappa DHCP och DNS en kort stund. Ta en backup först, se `aterstallning.md`.

```bash
sudo apt update && sudo apt upgrade
```

Kör sedan kontrollen högst upp i dokumentet.

## Felsökning

| Det du ser | Trolig orsak | Gör så här |
|---|---|---|
| Klienten får ingen adress | Kea är stoppad | Kontrollera med `systemctl status kea-dhcp4-server` |
| Kea visar `failed` och loggen säger `interface ... doesn't exist` | Fel kortnamn i konfigurationen | Jämför med `ip -br a` och rätta `interfaces` |
| `Syntax check failed` | Ett komma eller en klammer saknas | Felet visar filens rad och tecken |
| `Unable to open file` när Kea testas | Testet körs som root | Använd `sudo -u _kea` |
| `named` är `active` men `dig` ger `SERVFAIL` | Zonfilen är trasig | Kör `named-checkzone`, som visar raden |
| Ett nytt namn hittas inte | Zonen är inte inläst | Höj `Serial` och kör `sudo systemctl reload named` |

Loggarna läses så här:

```bash
sudo journalctl -u kea-dhcp4-server -n 50 --no-pager
sudo journalctl -u named -n 50 --no-pager
```
