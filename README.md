# LAN Blaster för Windows

Ett retroinspirerat arenaspel för **2–16 spelare på LAN eller över internet**, en spelare per dator. Du kan också träna mot botar utan internetanslutning.

## Senaste version: 1.4.4

**[Ladda ner LAN Blaster för Windows x64](https://github.com/idainfront-ab/lan-blaster-downloads/releases/download/v1.4.4/LAN_Blaster_1.4.4_Windows.zip)**

[Versionsnyheter](https://github.com/idainfront-ab/lan-blaster-downloads/releases/tag/v1.4.4) · [Kontrollsumma SHA-256](https://github.com/idainfront-ab/lan-blaster-downloads/releases/download/v1.4.4/LAN_Blaster_1.4.4_Windows.zip.sha256) · [Tidigare versioner](https://github.com/idainfront-ab/lan-blaster-downloads/releases)

## Nytt i 1.4.4

**Uppdatera alla spelare till 1.4.4.** Den ordinarie internetservern kräver nu 1.4.4. Välj **Multiplayer → Internet** för att skapa ett rum eller ansluta till en match. Den fristående Windows-versionen och BeaconBox-versionen kan spela ihop i vanliga internetrum och på LAN.

- Spelet körs på Godot 4.8. Windows-paketet här på GitHub fungerar utan BeaconBox. Practice och LAN fungerar även utan internet.
- LAN använder nu UDP 24600 för spel och 24601 för Nearby Games.
- I den separata BeaconBox-versionen visas **Multiplayer → BeaconBox · Friends and servers** när du är inloggad. Du kan bjuda in vänner till en match på din dator, ansluta via en inbjudan eller välja en server. Ditt lokala spelarnamn sparas separat.
- Välj **Host for friends** för att vara värd. Vänner över internet behöver kunna nå UDP 24560 och 24561 på värddatorn. Matchen avslutas när värden lämnar.

Uppgifterna om privat testversion och serverns status i den medföljande `LAS_MIG.md` skrevs före lanseringen. Servern är nu uppdaterad.

## Kom igång

1. Packa upp hela ZIP-filen i en egen mapp. Starta `LANBlaster.exe` och behåll övriga filer i samma mapp.
2. Välj **Practice** för att träna. Under **Multiplayer** kan ni spela via **Internet** eller på LAN. För ett privat internetrum väljer värden **Private room** och delar koden från lobbyn. Övriga väljer **Join with code**.
3. På LAN väljer värden **Host LAN** och övriga **Join LAN**. Värdens lokala IP-adress och UDP-port fungerar som reservväg.
4. Använd samma spelversion på alla datorer. Välj **Match settings**, lägg vid behov till botar och låt alla spelare välja **Ready**.

WASD/piltangenter flyttar. Space placerar bomber, Q byter vapentyp och vänster Ctrl detonerar Time/Remote-bomber. E kastar bomber när förmågan finns. F1 öppnar den grafiska hjälpen; tangentbord och handkontroll stöds. Alt+Enter växlar fullscreen. Musik och ljudeffekter har separata reglage.

Standardportar: UDP **24600** för match och **24601** för lokal upptäckt. Tillåt spelet på Windows privata nätverk. Guide och motorns licenstexter finns i ZIP-filen. Denna utgåva innehåller inget Lab-program.

## Ikon på skrivbordet

Skapa en genväg till LANBlaster.exe och välj den medföljande LANBlaster.ico under Egenskaper → Genväg → Byt ikon. Programfilen är den oförändrade Godot-exportmallen; spelets fönster har LAN Blaster-ikonen.

## Återkoppling

Ange version, spelläge, bana, antal spelare och vad som hände när du rapporterar ett problem. Källkod och privata byggloggar publiceras inte här. Godot och dess beroenden har separata licenser som följer med spelet.
