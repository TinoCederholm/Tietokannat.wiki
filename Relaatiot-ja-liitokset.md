# Relaatiot

SQL-pohjaisissa tietokannoissa taulut liitetään toisiinsa relaatioiden avulla. Tämän tarkoituksena on varmistaa tietokannan tietojen järkevyys. Tästä käytetään nimitystä eheys (integrity)-. Tarkkaan ottaen taulujen yhteydessä puhutaan viite-eheydestä (referential integrity). Relaatiot syntyvät ns.
normalisoinnin tuloksena (normalization).

## Yksi-yhteen
Yksi-yhteen relaatio on sallittu, mutta tekee tietokannasta monimutkaisemman kuin olisi tarpeen. Seuraavassa kuvassa yksi-yhteen relaatio.

> _Yhdellä asiakkaalla on yksi Y-tunnus_

![](https://github.com/TinoCederholm/Tietokannat/blob/main/DocsPics/1_Yksi-yhteen-liitos.png)

Relaatio poistetaan ja sijoitetaan viiteavaintaulun sarakkeet perusavaintauluun.

![](https://github.com/TinoCederholm/Tietokannat/blob/main/DocsPics/2_purettu_yksi-yhteen-llitos.png)

## Yksi-moneen
Tämä on relaatio, jota tavoitellaan. Esimerkiksi asiakkaalla on monta yhteyshenkilöä. Yhteyshenkilöiden tiedot sijoitetaan omaan tauluun ja rivit kytketään asiakkaaseen viiteavaimen (foreign key) avulla.

![](https://github.com/TinoCederholm/Tietokannat/blob/main/DocsPics/3_yksi-moneen-liitos.png)

> Yhdellä asiakkaalla on monta yhteyshenkilöä

## Monta-moneen
Monta-moneen-relaatio on kielletty. Se puretaan kahdeksi yksi-moneen-relaatioksi uuden taulun eli ns. välittävän käsitteen avulla.

![](https://github.com/TinoCederholm/Tietokannat/blob/main/DocsPics/4_monta-moneen-liitos.png)

