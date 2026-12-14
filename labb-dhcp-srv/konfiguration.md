# labb-dhcp-srv: konfiguration

## Filer

| Fil | Innehåll |
|---|---|
| `/etc/netplan/00-installer-config.yaml` | Serverns egna IP-adresser |
| `/etc/kea/kea-dhcp4.conf` | DHCP: pool, lånetid, reservationer |
| `/etc/bind/named.conf.local` | Vilka domäner DNS-servern ansvarar för |
| `/etc/bind/zones/db.skamtochsido.intern` | Namn och adresser i domänen |
| `/var/lib/kea/kea-leases4.csv` | Aktuella lån. Skrivs av Kea, ändra inte för hand |

Ingen av filerna innehåller lösenord eller nycklar. Filen `/etc/bind/rndc.key` är hemlig och ska aldrig kopieras hit.

## DHCP

| Inställning | Värde |
|---|---|
| Nätverkskort | `enp0s8` |
| Pool | `192.168.50.100` till `192.168.50.200` |
| Lånetid | 600 sekunder som standard, högst 7200 |
| Gateway (option 3) | `192.168.50.1` |
| DNS-server (option 6) | `192.168.50.10` |
| Domän (option 15) | `skamtochsido.intern` |

| Reservation | MAC-adress | Adress |
|---|---|---|
| `labb-dhcp-klient` | `08:00:27:51:51:a0` | `192.168.50.20` |

## DNS

Zon: `skamtochsido.intern`, serienummer 2.

| Namn | Typ | Adress |
|---|---|---|
| `ns1` | A | `192.168.50.10` |
| `cloud` | A | `192.168.50.20` |
| `gateway` | A | `192.168.50.1` |

## Varför ser det ut så här?

| Val | Motivering |
|---|---|
| Kea i stället för ISC DHCP | ISC DHCP har inte underhållits sedan 2022 |
| Reservation i stället för fast adress på klienten | Alla adresser sköts på ett ställe |
| Reservationen ligger utanför poolen | Adressen kan inte delas ut till någon annan |
| DHCP lyssnar bara på `enp0s8` | Servern ska inte kunna störa andra nät |
| Kort lånetid | Ändringar slår igenom snabbt i labben. I drift är längre lånetid vanligare |
