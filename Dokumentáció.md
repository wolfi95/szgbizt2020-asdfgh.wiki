# Számítógép biztonság házi feladat dokumentáció
A feladat egy olyan online áruházat elkészítése volt, amiben egyedi formátumú animált képeket lehet vásárolni. A szoftverrel szemben elvárás, hogy a CAFF (CrySyS Animated File Format) formátumot kell támogatnia. További elvárás, hogy a teljes rendszer tartalmazzon HTTP(S) protokollon elérhető távoli szolgáltatást, valamint az ahhoz tartozó webes klienst. A rendszerrel szemben támasztott követelmény, hogy a felhasználók belépés után képesek legyenek CAFF fájlt feltölteni, letölteni, a fájlok között keresni, illetve a fájlokhoz megjegyzést hozzáfűzni. A rendszerben kell hogy legyen adminisztrátor felhasználó, aki a felhasználók adatait láthatja, illetve az összes fájl adatait módosíthatja, törölheti. Az alábbi dokumentuba az elkészült rednzser leírása kerül, a biztonsághoz kapcsolódó funkciókra és kérdésekre fókuszálva.

## Architektúra
A rendszer négy fő részből áll: A felhasználói webes felület REST Api-n kommunikál a szerverrel, mely  egy SQL adatbázisban tárolja a szükséges adatokat, a szerver pedig egy DLL formájában használja a c++ nyelven íródott parsert.

## Backend
A szerver .NET Core nyelven íródott, mely egy REST APIt ajánl ki és SQL adatbázisban tárolja a kívánt adatokat, illetve a fájlrendszeren a CAFF és CIFF fájlokat. A kliens és a szerver közötti kommunikáció biztonságos lebonyolítását a szerver HTTPS konfigurációja biztosítja. A gyakori támadások elleni védelem érdekében a Security Code Scan eszközt használtuk, mely segít kiszűrni az Injection, XSS, Kriptográfiai, stb. kódolási problémákat statikus kódelemzéssel. A következő támadások ellen gondoltuk végig külön a védekezés módjait: 
* Man in the middle / information disclosure: HTTPS használatával és modern REST API technológiák alkalmazásával a problém,a elkerülhető.
* DOS/DDOS: Léteznek ugyan az alkalmazás kódjában implementálható technológiák melyekkel korlátozhatóak az api felé tett kérések, ám a mai web szerver alkalmazások már sokkal jobban kezelik az ilyne jellegű támadások elleni védekezést, mint amit kézzel készíteni tudnánk.
* Cross Site Scripting: A .NEt core keretrendszer beépített megoldást nyújt erre a problémára, konfigurálható azoknak a weboldalaknak a listája, melyektől a szerver fogad kéréseket.
* SQL Injection: A Linq keretrendszer automatikus védelmet ad a parancsbeszúrásos támadások ellen.
* Path traversal: A biztonsági tesztelés során ez volt az egyetlen támadási mód melyre nem gondoltunk a fejlesztés előtt és az SCS tool híta fel rá a figyelmünket. A fájl elérés esetén a fájlműveleteket csak úgy szabad végezni, ha a felhasználó által szolgáltatott (pl.) fájlnév validálva lett. Szerencsére erre a problémára is létezik beépített validáló függvény.
* Hamisítás/Megszemélyesítés: Bejelentkezés során JWT tokent használunk, melybe bele vannak téve a felhasználó adatai.
Mivel a CPP modult DLL-ként használja a program, a memóriaterület egyezik a két program futásánál, így nem kell tartani hibás memória terület eléréstől.

## CPP komponens
A külső komponens leírása [itt](https://github.com/wolfi95/szgbizt2020-asdfgh/wiki/Nat%C3%ADv-komponens) található

## Frontend