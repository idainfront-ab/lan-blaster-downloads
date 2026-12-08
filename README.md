# LAN Blaster för Windows

Ett retroinspirerat arenaspel för **2–16 spelare på LAN**, en spelare per dator, med Practice och botar. Internet behövs inte när spelet är nedladdat.

## Senaste version: 1.4.0

**[Ladda ner LAN Blaster för Windows x64](https://github.com/idainfront-ab/lan-blaster-downloads/releases/download/v1.4.0/LAN_Blaster_1.4.0_Windows.zip)**

[Versionsnyheter](https://github.com/idainfront-ab/lan-blaster-downloads/releases/tag/v1.4.0) · [Kontrollsumma SHA-256](https://github.com/idainfront-ab/lan-blaster-downloads/releases/download/v1.4.0/LAN_Blaster_1.4.0_Windows.zip.sha256) · [Tidigare versioner](https://github.com/idainfront-ab/lan-blaster-downloads/releases)

## Nytt i 1.4.0

- **Internet** öppnar privata rum på en dedikerad server. Skapa ett rum med den valda banan, reglerna och spelarantalet. Dela koden så att vänner kan ansluta. Matchen startar när det valda antalet spelare är redo.
- Serverlistan har en förvald LAN Blaster-server och stöd för att spara egna HTTPS-adresser. En kod hör till servern som utfärdade den.
- Synliga rum visas för andra på den valda servern och går att ansluta till direkt i listan. Privata rum kräver kod. Listan visar även om ett synligt rum är fullt eller spelar.
- Lobbyn anger om matchen spelas över LAN eller Internet. Tournament är dolt från huvudmenyn.
- Internetprov loggar ping, variation i ping, tillförlitlig ENet-paketförlust och glapp mellan speluppdateringar. Klientrapporten heter `online-network.jsonl` i spelets Godot-datamapp.
- Spelets uppdateringar fortsätter att hämtas från den vanliga GitHub-sidan.

## Kom igång

1. Ladda ner och packa upp hela ZIP-filen till en vanlig mapp. Starta `LANBlaster.exe`; behåll PCK-filen och övriga filer i samma mapp.
2. Välj Practice, eller låt en person skapa en lobby med Host LAN. Övriga väljer Join LAN och matchen i listan. Värdens lokala IP-adress och UDP-port fungerar som reservväg.
3. Alla använder samma version och paketvariant. Välj Match settings, lägg vid behov till botar och gör alla spelare Ready innan matchen startas.

WASD/piltangenter flyttar. Space placerar bomber, Q byter vapentyp och vänster Ctrl detonerar Time/Remote-bomber. E kastar bomber när förmågan finns. F1 öppnar den grafiska hjälpen; tangentbord och handkontroll stöds. Alt+Enter växlar fullscreen. Musik och ljudeffekter har separata reglage.

Standardportar: UDP **24560** för match och **24561** för lokal upptäckt. Tillåt spelet på Windows privata nätverk. Guide och motorns licenstexter finns i ZIP-filen. Denna utgåva innehåller inget Lab-program.

## Ikon på skrivbordet

Skapa en genväg till LANBlaster.exe och välj den medföljande LANBlaster.ico under Egenskaper → Genväg → Byt ikon. Programfilen är den oförändrade Godot-exportmallen; spelets fönster har LAN Blaster-ikonen.

## Återkoppling

Ange version, spelläge, bana, antal spelare och vad som hände när du rapporterar ett problem. Källkod och privata byggloggar publiceras inte här. Godot och dess beroenden har separata licenser som följer med spelet.
