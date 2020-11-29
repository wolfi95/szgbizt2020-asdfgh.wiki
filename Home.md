# Számítógép biztonság 2020 - asdfgh
## 1) Tervezés
Ebben a fázisban a rendszer architektúra terveit készítettük el az SDL folyamat requirement és design fázisait követve. 

Az elkészült dokumentum az alábbi linken található meg: 
 * [tervezési dokumentum](https://docs.google.com/document/d/16zoKq013xMlYxVu0ZpfUddU7cfxhvpS0e8x6WKo-zDM/edit?ts=5f848053#heading=h.2u1itrh79azk)

Továbbá létrehoztunk egy tesztelési tervet is: 
 * [tesztelési terv](https://docs.google.com/document/d/1la3EGyWoO0otQZ12JRpEXrqMHO2U2UteMzB35X6XvHo/edit?usp=sharing)

## 2) Natív komponens
Ebben a fázisban kerül megvalósításra a natív CAFF parser.

Az elkészült parser a [caffparser](https://github.com/wolfi95/szgbizt2020-asdfgh/tree/caffparser) branchen található. Jelenleg buildelés után exe-ként futattható.

A parser két paramétert vár:
1. A forrás CAFF fájl neve
2. A kimeneti BMP fájl neve

Példa: `caff_parser.exe ../../caff_files/1.caff preview.bmp`
 
## 3) Dokumentáció
Az elészült rendszer dokumentációja [itt](https://github.com/wolfi95/szgbizt2020-asdfgh/wiki/Dokument%C3%A1ci%C3%B3) érhető el.