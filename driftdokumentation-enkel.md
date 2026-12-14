# Driftdokumentation: nätverkstjänster, Hopp & Studs AB (enkel version)

> Påhittat exempel. Alla detaljer finns i [den fullständiga versionen](driftdokumentation-exempel.md).

**Ägare:** Robin Studs, IT-ansvarig. **Reserv:** Kim Hoppman, IT-tekniker. **Uppdaterad:** 2026-12-14

## 1. Vad gör systemet?

Det ger alla datorer en adress (DHCP), översätter namn till adresser (DNS) och lagrar företagets filer.

![Nätöversikt](bilder/natoversikt.png)

| Server | Uppgift | Adress | Program | Om den stannar |
|---|---|---|---|---|
| HS-FW01 | Brandvägg | `10.20.10.1` | pfSense CE 2.9.2 | Ingen når internet eller andra nät |
| HS-NS01 | DNS och DHCP | `10.20.10.11` | BIND 9.20.24, Kea 3.0.3 | Nya datorer får ingen adress |
| HS-NS02 | Reserv för DNS | `10.20.10.12` | BIND 9.20.24 | Märks inte direkt |
| HS-FIL01 | Filer och backup | `10.20.10.20` | Samba 4.23.6, restic 0.18.1 | Delade mappar slutar fungera |

De tre sista servrarna kör Ubuntu Server 26.04.1 LTS.

## 2. Nät och brandvägg

| Nät | Adresser | Får nå |
|---|---|---|
| VLAN 10 Servrar | `10.20.10.0/24` | Internet, för uppdateringar, backup och DNS |
| VLAN 20 Klienter | `10.20.20.0/24` | DNS, DHCP, delade mappar och webben |
| VLAN 99 Drift | `10.20.99.0/24` | Servrarna med SSH, brandväggens inloggning, DNS och webben |

Allt annat är blockerat. Inget är öppet från internet.

## 3. Var ligger inställningarna?

| Tjänst | Server | Fil |
|---|---|---|
| DHCP | HS-NS01 | `/etc/kea/kea-dhcp4.conf` |
| DNS | HS-NS01 | `/etc/bind/zones/db.hoppstuds.internal` |
| Delade mappar | HS-FIL01 | `/etc/samba/smb.conf` |

Lösenord och nycklar finns i lösenordshanteraren under `Drift`. De skrivs aldrig här.

## 4. Kontrollera varje morgon

| Kontroll | Kommando | Rätt svar |
|---|---|---|
| DNS | `dig @10.20.10.11 hoppstuds.internal SOA +short` | En rad med ett serienummer |
| DHCP, på HS-NS01 | `systemctl is-active kea-dhcp4-server` | `active` |
| Backup | Läs rapporten från i natt | `OK` |

## 5. Om något går fel

| Det du ser | Gör så här |
|---|---|
| Ny dator får ingen adress | På HS-NS01: `sudo journalctl -u kea-dhcp4-server -n 50` |
| Namn fungerar inte | På HS-NS01: `sudo named-checkzone hoppstuds.internal /etc/bind/zones/db.hoppstuds.internal` |
| Inget fungerar | Kontrollera HS-FW01 först |

Kommer du inte vidare: ring Robin Studs. Är brandväggen nere eller misstänker du intrång, ring inom 15 minuter.

## 6. Återställa en server

Backup tas varje natt och sparas även utanför företaget.

1. Stäng av den gamla servern.
2. Installera samma system med samma namn och adress.
3. Installera programmen och lägg tillbaka filerna från backupen.
4. Gör morgonkontrollen och testa från en klient.

Senast provat på HS-NS01: 2026-10-08. Det tog 1 timme och 20 minuter.

## 7. Kända risker

- Det finns bara en DHCP-server och en brandvägg.
- Bytet till reservbrandväggen är inte övat.
