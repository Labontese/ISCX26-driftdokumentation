# Driftdokumentation, Hopp & Studs AB

Gruppövning i ISCX26, kursen Grundkurs nätverk och systemtjänster, 2026-12-14. Uppgiften var att skriva en policy för driftdokumentation och överlämning. Repot visar också hur dokumentation enligt policyn kan se ut.

## Innehåll

| Fil | Vad den är till för |
|---|---|
| [policy-driftdokumentation.md](policy-driftdokumentation.md) | Policyn: syfte, struktur, säkerhet och checklista för överlämning |
| [driftdokumentation-enkel.md](driftdokumentation-enkel.md) | Enkel version av exemplet, för en snabb överblick |
| [driftdokumentation-exempel.md](driftdokumentation-exempel.md) | Fullständigt exempel för ett helt företagsnät med brandvägg, DNS, DHCP och filserver |
| [bilder/natoversikt.drawio](bilder/natoversikt.drawio) | Nätöversikt och brandväggsregler, öppnas i draw.io |
| [labb-dhcp-srv/oversikt.md](labb-dhcp-srv/oversikt.md) | Dokumentation av en riktig labbserver med DHCP och DNS |
| [overlamningar/2026-12-14-labb-dhcp-srv.md](overlamningar/2026-12-14-labb-dhcp-srv.md) | Checklistan ifylld för labbservern |
| [presentationsstod.md](presentationsstod.md) | Stöd till överlämningsmötet |

Börja med policyn, läs sedan den enkla versionen och använd den fullständiga när du behöver detaljerna.

## Vad är påhittat och vad är testat?

| Del | Påhittat | Testat |
|---|---|---|
| Hopp & Studs AB | Företaget, personerna, adresserna, datumen och återställningstiderna | Programversionerna är riktiga. Brandväggsreglerna, zonkopieringen, Samba och backupen är inte provade |
| `labb-dhcp-srv` | Ingenting | DHCP, DNS och återställning i en ny virtuell maskin, 2026-12-14 |
