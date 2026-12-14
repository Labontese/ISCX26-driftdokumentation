# Driftdokumentation: nätverkstjänster, Hopp & Studs AB

> Exempel som följer policyn. Miljön, namnen, adresserna och datumen är påhittade.

| | |
|---|---|
| Version | Se Git-historiken |
| Klassning | Intern |
| Systemägare | Robin Studs, IT-ansvarig |
| Reserv | Kim Hoppman, IT-tekniker |
| Senast granskad | 2026-12-14 av Kim Hoppman |

## 1. Översikt

Systemet ger alla datorer på Hopp & Studs AB en adress, gör att de hittar varandra med namn och lagrar företagets filer.

![Nätöversikt med brandvägg, tre VLAN, servrar och versioner](bilder/natoversikt.png)

Bilden ändras i [natoversikt.drawio](bilder/natoversikt.drawio), som öppnas i draw.io. Spara en ny PNG i samma pull request.

| Server | System | Uppgift | Adress |
|---|---|---|---|
| HS-FW01 | pfSense CE 2.9.2 | Gateway, regler mellan näten, DHCP-relä och tid (NTP) | `.1` i varje VLAN |
| HS-NS01 | Ubuntu Server 26.04.1 LTS | DNS (BIND9, original) och DHCP (Kea) | `10.20.10.11` |
| HS-NS02 | Ubuntu Server 26.04.1 LTS | DNS (BIND9, kopia) | `10.20.10.12` |
| HS-FIL01 | Ubuntu Server 26.04.1 LTS | Delade mappar (Samba) och backup | `10.20.10.20` |

**Om något stannar**

| Server | Följd | Prioritet |
|---|---|---|
| HS-FW01 | Ingen når internet eller andra nät | 1 |
| HS-NS01 | Nya datorer får ingen adress. Namn fungerar fortfarande via HS-NS02 | 2 |
| HS-FIL01 | Delade mappar och nattens backup stannar | 2 |
| HS-NS02 | Märks inte direkt, men det finns ingen reserv för DNS | 3 |

## 2. Konfiguration

### Programversioner

Kontrollerade 2026-12-14. Tabellen uppdateras vid varje uppgradering och vid granskningen var sjätte månad.

| Server | Programvara | Version | Paketversion |
|---|---|---|---|
| HS-FW01 | pfSense CE | 2.9.2 | |
| HS-NS01, HS-NS02, HS-FIL01 | Ubuntu Server | 26.04.1 LTS | |
| HS-NS01, HS-NS02, HS-FIL01 | Linuxkärna | 7.0.0-38 | `7.0.0-38-generic` |
| HS-NS01, HS-NS02, HS-FIL01 | OpenSSH | 10.2p1 | `1:10.2p1-2ubuntu3.8` |
| HS-NS01, HS-NS02 | BIND9 | 9.20.24 | `1:9.20.24-1ubuntu0.5` |
| HS-NS01 | Kea DHCP | 3.0.3 | `3.0.3-1` |
| HS-FIL01 | Samba | 4.23.6 | `2:4.23.6+dfsg-1ubuntu2.4` |
| HS-FIL01 | restic (backup) | 0.18.1 | `0.18.1-3ubuntu1` |

Så här läser du av versionerna på en Ubuntu-server:

```bash
lsb_release -d
uname -r
dpkg -l bind9 kea-dhcp4-server samba restic openssh-server | grep ^ii
```

**Hur länge versionerna får säkerhetsuppdateringar**

| Programvara | Till | Att tänka på |
|---|---|---|
| Ubuntu 26.04 LTS | Våren 2031 | Gäller även BIND9, Kea, Samba, restic och OpenSSH, eftersom de installeras från Ubuntus eget arkiv (`main`) |
| pfSense CE 2.9 | Tills nästa version har släppts | Nästa är 26.10. Den ersätter både CE och Plus. Läs versionsnyheterna innan uppgradering |

Ubuntu lägger in säkerhetsfixar utan att byta versionsnummer på programmet. Jämför därför paketversionen, inte bara `9.20.24`, när du kontrollerar om en brist är åtgärdad.

**Uppdateringar**

- Säkerhetsuppdateringar installeras automatiskt varje natt med `unattended-upgrades`.
- Omstart och övriga uppdateringar görs första tisdagen varje månad. Börja med HS-NS02, gör morgonkontrollen och ta sedan HS-NS01. Då fungerar DNS hela tiden.
- HS-FW01 uppgraderas för hand utanför arbetstid, eftersom hela nätet stannar under omstarten. Spara konfigurationen först.

### Nätverk

| VLAN | Namn | Nät | Gateway | Adresser |
|---|---|---|---|---|
| 10 | Servrar | `10.20.10.0/24` | `10.20.10.1` | Fasta |
| 20 | Klienter | `10.20.20.0/24` | `10.20.20.1` | DHCP, `.100` till `.200` |
| 99 | Drift | `10.20.99.0/24` | `10.20.99.1` | Fasta |

### Brandväggsregler på HS-FW01

Reglerna ligger på det nät där trafiken kommer in. De läses uppifrån och ned, och den första som stämmer gäller. Ordningen är därför viktig: K5 och K6 måste stå före K7, annars når klienterna webbgränssnitt på de interna näten. Svar på tillåten trafik släpps igenom automatiskt.

Samma tabell finns som [bild](bilder/brandvaggsregler.png).

**Namn (alias) i reglerna**

| Namn | Betyder |
|---|---|
| Interna nät | `10.20.10.0/24`, `10.20.20.0/24` och `10.20.99.0/24` |
| Alla servrar | `10.20.10.11`, `10.20.10.12` och `10.20.10.20` |
| Brandväggen | Alla adresser på HS-FW01, även den mot internet (`This Firewall` i pfSense) |
| Internet | Alla adresser. De interna näten är redan blockerade av regeln ovanför |

**Trafik in från Internet (WAN)**

| Nr | Åtgärd | Från | Till | Port | Varför |
|---|---|---|---|---|---|
| W1 | Blockera | Alla | Alla | Alla | Inget är öppet från internet, inte heller fjärråtkomst |

**Trafik in från VLAN 20 Klienter**

| Nr | Åtgärd | Från | Till | Port | Varför |
|---|---|---|---|---|---|
| K1 | Tillåt | Klientnätet | HS-NS01, HS-NS02 | 53/udp, 53/tcp | DNS |
| K2 | Tillåt | Klientnätet | HS-NS01 | 67/udp | Förnya en adress. Det går direkt till servern, inte via relä |
| K3 | Tillåt | Klientnätet | HS-FIL01 | 445/tcp | Delade mappar |
| K4 | Tillåt | Klientnätet | 10.20.20.1 | 123/udp | Rätt tid (NTP) |
| K5 | Blockera | Klientnätet | Brandväggen | Alla | Skyddar brandväggens inloggning |
| K6 | Blockera | Klientnätet | Interna nät | Alla | Klienter når inte SSH eller driftnätet |
| K7 | Tillåt | Klientnätet | Internet | 80/tcp, 443/tcp | Webb |
| K8 | Blockera | Alla | Alla | Alla | Allt annat, till exempel DNS-servrar på internet |

**Trafik in från VLAN 10 Servrar**

| Nr | Åtgärd | Från | Till | Port | Varför |
|---|---|---|---|---|---|
| S1 | Tillåt | HS-NS01 | 10.20.20.1 | 67/udp | DHCP-svar tillbaka till reläet |
| S2 | Tillåt | Servernätet | 10.20.10.1 | 123/udp | Rätt tid (NTP) |
| S3 | Blockera | Servernätet | Brandväggen | Alla | Skyddar brandväggens inloggning |
| S4 | Blockera | Servernätet | Interna nät | Alla | En kapad server når inte klienter eller driftnätet |
| S5 | Tillåt | HS-NS01, HS-NS02 | Internet | 53/udp, 53/tcp | Slå upp namn på internet |
| S6 | Tillåt | Servernätet | Internet | 80/tcp, 443/tcp | Uppdateringar och extern backup |
| S7 | Blockera | Alla | Alla | Alla | Allt annat |

**Trafik in från VLAN 99 Drift**

| Nr | Åtgärd | Från | Till | Port | Varför |
|---|---|---|---|---|---|
| D1 | Tillåt | Driftnätet | 10.20.99.1 | 443/tcp | Brandväggens webbgränssnitt |
| D2 | Tillåt | Driftnätet | Alla servrar | 22/tcp | SSH, bara med nyckel |
| D3 | Tillåt | Driftnätet | HS-NS01, HS-NS02 | 53/udp, 53/tcp | DNS och morgonkontrollen |
| D4 | Tillåt | Driftnätet | Alla servrar, 10.20.99.1 | ICMP echo | Ping vid felsökning |
| D5 | Tillåt | Driftnätet | 10.20.99.1 | 123/udp | Rätt tid (NTP) |
| D6 | Blockera | Driftnätet | Brandväggen | Alla | Bara D1, D4 och D5 får nå brandväggen |
| D7 | Blockera | Driftnätet | Interna nät | Alla | Driftnätet når bara det som D2 till D4 tillåter |
| D8 | Tillåt | Driftnätet | Internet | 80/tcp, 443/tcp | Webb och nedladdning av verktyg |
| D9 | Blockera | Alla | Alla | Alla | Allt annat |

**Övriga inställningar på HS-FW01**

| Inställning | Värde | Varför |
|---|---|---|
| NAT ut | Automatisk | De interna näten delar på en adress mot internet |
| Portvidarebefordran | Ingen | Inget ska nås från internet |
| DHCP-relä | Från VLAN 20 till `10.20.10.11` | Klienternas första fråga når annars inte ett annat nät |
| IPv6 | Används inte, blockeras | Annars behövs samma regler en gång till för IPv6 |
| Loggning | På för alla blockerande regler | Behövs vid felsökning och misstänkt intrång |
| Anti-lockout-regeln | Avstängd, efter att D1 har testats | Den öppnar annars webbgränssnittet från ett helt nät |

**Trafik som brandväggen inte ser**

Servrarna i VLAN 10 pratar direkt med varandra, så brandväggen kan inte stoppa den trafiken. Där skyddar servrarnas egna inställningar:

| Från | Till | Port | Skydd |
|---|---|---|---|
| HS-NS02 | HS-NS01 | 53/tcp | Zonen lämnas bara ut till den som har TSIG-nyckeln |
| HS-NS01, HS-NS02 | HS-FIL01 | 22/tcp | Backup med en egen SSH-nyckel per server |

### Tjänster

| Tjänst | Viktig inställning | Fil |
|---|---|---|
| DNS | Zon `hoppstuds.internal`. Bara HS-NS02 får hämta kopian, med TSIG-nyckel | `/etc/bind/named.conf.local` |
| DNS-poster | Namn och adresser | `/etc/bind/zones/db.hoppstuds.internal` |
| DHCP | Lånetid 8 timmar | `/etc/kea/kea-dhcp4.conf` |
| Delade mappar | Rättigheter per grupp, minst SMB3 | `/etc/samba/smb.conf` |

### Hemligheter

Värdena står aldrig här, bara var de finns.

| Hemlighet | Finns i | Byts |
|---|---|---|
| TSIG-nyckeln `hs-transfer` | `/etc/bind/keys/hs-transfer.key` på båda DNS-servrarna, och lösenordshanteraren: `Drift/TSIG hs-transfer` | Varje år, och när någon med åtkomst slutar |
| Nödkonto på servrarna | Lösenordshanteraren: `Drift/Nödkonto` | Efter varje användning |
| Backupens krypteringsnyckel | Lösenordshanteraren och ett förseglat kuvert i kassaskåpet | När någon med åtkomst slutar |

### Varför ser det ut så här?

| Val | Motivering |
|---|---|
| Två DNS-servrar | Namn fungerar även när en server startas om |
| En DHCP-server | Lånetiden på 8 timmar ger tid att laga den. Det är en medveten risk |
| TSIG mellan DNS-servrarna | Ingen annan kan hämta hela listan över företagets namn |
| Eget nät för drift | En smittad klient når inte SSH på servrarna |
| Klienter får bara använda våra DNS-servrar | Interna namn fungerar alltid, och vi kan se misstänkta uppslag |
| Servrarna når hela internet på 80 och 443 | Ubuntus uppdateringsservrar byter adress. Det är en medveten risk |

## 3. Drift

### Varje morgon

| Kontroll | Kommando | Rätt svar |
|---|---|---|
| DNS på HS-NS01 | `dig @10.20.10.11 hoppstuds.internal SOA +short` | Ett svar med serienummer |
| DNS på HS-NS02 | `dig @10.20.10.12 hoppstuds.internal SOA +short` | Samma serienummer som HS-NS01 |
| DHCP på HS-NS01 | `systemctl is-active kea-dhcp4-server` | `active` |
| Disken på HS-FIL01 | `df -h` | Minst 20 % ledigt |
| Backup | Läs rapporten från i natt | `OK` |

### Lägga till ett namn i DNS

1. Skapa en gren i Git och beskriv ändringen i en pull request.
2. När den är godkänd: lägg till raden i zonfilen på HS-NS01 och höj `Serial` med 1.
3. Kontrollera och läs in:

```bash
sudo named-checkzone hoppstuds.internal /etc/bind/zones/db.hoppstuds.internal
sudo systemctl reload named
```

4. Kontrollera att båda DNS-servrarna har det nya serienumret.

**Ångra:** lägg tillbaka den gamla raden, höj `Serial` igen och läs in på nytt.

### Ändra en brandväggsregel

1. Beskriv ändringen i en pull request: vilken regel, varför, och hur den testas.
2. När den är godkänd: spara konfigurationen i pfSense under `Diagnostics > Backup & Restore`.
3. Gör ändringen. Skriv regelns nummer i fältet `Description`.
4. Testa både det som ska fungera och det som ska vara stängt:

| Från | Kommando | Rätt resultat | Regel |
|---|---|---|---|
| Klient | `dig @10.20.10.11 hoppstuds.internal SOA +short` | Svar | K1 |
| Klient | `nc -zvw3 10.20.10.20 445` | Öppen | K3 |
| Klient | `nc -zvw3 10.20.10.11 22` | Tidsgräns | K6 |
| Klient | `nc -zvw3 10.20.20.1 443` | Tidsgräns | K5 |
| Klient | `dig @9.9.9.9 example.com +time=3 +tries=1` | Tidsgräns | K8 |
| HS-FIL01 | `nc -zvw3 10.20.99.1 443` | Tidsgräns | S3 |
| Drift | `nc -zvw3 10.20.10.11 22` | Öppen | D2 |

**Ångra:** välj den förra versionen under `Diagnostics > Backup & Restore > Config History`.

### Felsökning

| Det du ser | Trolig orsak | Gör så här |
|---|---|---|
| Ny dator får ingen adress | Kea är stoppad, eller reläet på HS-FW01 fungerar inte | `sudo journalctl -u kea-dhcp4-server -n 50`. Syns ingen fråga alls: kontrollera reläet. Syns frågan men datorn får inget svar: kontrollera regel S1 |
| Något fungerar inte mellan två nät | En brandväggsregel stoppar trafiken | Sök på avsändarens adress i pfSense under `Status > System Logs > Firewall`. Regelns nummer står i loggen |
| `named` är `active` men namn ger `SERVFAIL` | Fel i zonfilen | Kör `named-checkzone`, som visar raden |
| Olika serienummer på DNS-servrarna | `Serial` höjdes inte, eller TSIG-nyckeln skiljer sig | `sudo journalctl -u named -n 50` på HS-NS02 |
| IP-adresser fungerar men inte namn | DNS | Prova båda servrarna med `dig` |

### När ska någon kontaktas?

| Läge | Exempel | Kontakta | Inom |
|---|---|---|---|
| Kritiskt | Brandväggen är nere, eller misstänkt intrång | Robin Studs och ledningen | 15 minuter |
| Allvarligt | DHCP eller delade mappar är nere | Robin Studs | 1 timme |
| Mindre | HS-NS02 är nere | Kim Hoppman | Nästa arbetsdag |

## 4. Backup och återställning

| | Innehåll | När | Sparas |
|---|---|---|---|
| Filer | Delade mappar | Varje natt kl. 02:00 | 30 dagar |
| Konfiguration | Filerna i avsnitt 2 från alla servrar, och `config.xml` från HS-FW01. Den innehåller hemligheter och sparas bara krypterad | Varje natt kl. 01:00 | 90 dagar |
| Extern kopia | Båda ovan, krypterade | Varje natt kl. 05:00 | 90 dagar |

| Vad | Data som högst får gå förlorad (RPO) | Längsta tid att återställa (RTO) | Senast provat | Uppmätt tid |
|---|---|---|---|---|
| HS-FW01 | 24 timmar | 2 timmar | Inte provat | |
| En fil | 24 timmar | 1 timme | 2026-11-20 | 10 minuter |
| HS-NS01 | 24 timmar | 4 timmar | 2026-10-08 | 1 timme 20 minuter |
| HS-FIL01 | 24 timmar | 8 timmar | 2026-09-15 | 6 timmar |
| HS-NS02 | 24 timmar | 8 timmar | Inte provat | |

**Återställa HS-FW01**

1. Hämta reservenheten och koppla in en dator direkt i den. Anslut inte reservenheten till nätet ännu.
2. Installera pfSense CE 2.9.2, samma version som backupen kommer från.
3. Läs tillbaka `config.xml` under `Diagnostics > Backup & Restore`. Krypteringsnyckeln finns i lösenordshanteraren. Når du inte den, använd kuvertet i kassaskåpet.
4. Kontrollera att rätt nätverkskort används för internet och för de tre VLAN. Korten kan ha andra namn på reservenheten.
5. Koppla ur den gamla brandväggen och flytta kablarna till reservenheten.
6. Kör testerna i avsnittet "Ändra en brandväggsregel" och gör morgonkontrollen.

**Återställa HS-NS01**

1. Kontrollera att den gamla servern är avstängd, annars krockar adresserna.
2. Installera Ubuntu Server 26.04 LTS med samma namn och adress.
3. Installera `kea-dhcp4-server` och `bind9`.
4. Lägg tillbaka konfigurationen från backupen och TSIG-nyckeln från lösenordshanteraren.
5. Testa filerna:

```bash
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo named-checkconf
sudo named-checkzone hoppstuds.internal /etc/bind/zones/db.hoppstuds.internal
```

6. Starta om tjänsterna och gör morgonkontrollen.
7. Låt en klient hämta en ny adress och slå upp ett namn.

**Återställa HS-NS02**

Följ samma steg, men installera bara `bind9` och hoppa över kontrollerna av Kea och zonfilen. Zonen hämtas från HS-NS01. Kontrollera att serienumret är detsamma på båda servrarna.

**Återställa HS-FIL01**

1. Installera Ubuntu Server 26.04 LTS med samma namn och adress.
2. Installera `samba` och `restic`.
3. Hämta krypteringsnyckeln från lösenordshanteraren och lägg tillbaka konfigurationen från den externa kopian.
4. Läs tillbaka filerna från den externa kopian. Lägg dem i en tom mapp först och kontrollera dem.
5. Flytta filerna på plats och starta om Samba.
6. Låt en person från varje grupp öppna sin mapp från en klient.

## 5. Kända risker

| Risk | Följd | Plan | Ansvarig |
|---|---|---|---|
| Bara en DHCP-server | Nya datorer får ingen adress om den stannar | Sätt upp en reserv senast 2027-03-31 | Kim Hoppman |
| Servrarna når hela internet på 80 och 443 | En kapad server kan skicka ut data | Begränsa till kända adresser via en proxy senast 2027-06-30 | Robin Studs |
| Bara en brandvägg | Hela nätet stannar om den går sönder | Reservenhet finns i förrådet. Öva bytet senast 2027-02-28 | Robin Studs |

## 6. Överlämning

- [ ] **Tekniken är verifierad:** morgonkontrollen är godkänd och resultatet sparat
- [ ] **Dokumentationen är provad:** mottagaren har lagt till ett DNS-namn utan hjälp
- [ ] **Återställningen är testad:** resultatet står i avsnitt 4
- [ ] **Åtkomsten är flyttad:** nya SSH-nycklar fungerar, de gamla är borttagna och TSIG-nyckeln är bytt
- [ ] **Genomgången är gjord:** risker och kontaktvägar är genomgångna

| | Namn | Datum | Signatur |
|---|---|---|---|
| Lämnar över | | | |
| Tar emot | | | |
