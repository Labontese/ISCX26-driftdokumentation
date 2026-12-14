# labb-dhcp-srv: backup och återställning

## Vad som kopieras

De fyra konfigurationsfilerna i `konfiguration.md`. Lånen kopieras inte, eftersom klienterna begär nya.

| | |
|---|---|
| Hur ofta | Före varje ändring |
| Förvaras | Ingen backup är sparad ännu. Den ska ligga på en annan dator än servern |
| Automatisk backup | Nej, saknas |

## Ta en backup

På servern:

```bash
sudo tar -C / -czf ~/labb-dhcp-srv.tar.gz \
  etc/kea/kea-dhcp4.conf \
  etc/bind/named.conf.local \
  etc/bind/zones \
  etc/netplan/00-installer-config.yaml
```

Hämta sedan filen till en annan dator:

```bash
scp -P 2231 daniel@127.0.0.1:labb-dhcp-srv.tar.gz .
```

## Återställa på en ny server

Förutsättning: Ubuntu 26.04 med två nätverkskort som heter `enp0s3` och `enp0s8`. Den gamla servern ska vara avstängd, annars krockar adresserna.

1. Kopiera `labb-dhcp-srv.tar.gz` till hemkatalogen på den nya servern.
2. Installera programmen och packa upp filerna:

```bash
sudo apt update
sudo apt install -y kea-dhcp4-server bind9 bind9-utils bind9-dnsutils
sudo tar -C / -xzf ~/labb-dhcp-srv.tar.gz
sudo netplan apply
```

3. Kontrollera filerna:

```bash
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo named-checkconf
sudo named-checkzone skamtochsido.intern /etc/bind/zones/db.skamtochsido.intern
```

4. Starta om tjänsterna och kör kontrollen i `drift.md`:

```bash
sudo systemctl restart kea-dhcp4-server named
```

## Senaste återställningstest

| | |
|---|---|
| Datum | 2026-12-14 |
| Metod | Filerna återställdes i en ny virtuell maskin utan DHCP och DNS |
| Resultat | Alla kontroller godkända. Båda tjänsterna var igång, även efter omstart, och `cloud` gav `192.168.50.20` |
| Inte testat | Att en klient får adress från den återställda servern |
