# SQL Server Express
Tietokannan asennustiedostot löytyvät [Microsoftin viralliselta lataussivulta](https://www.microsoft.com/en-us/Download/confirmation.aspx?id=101064)

## keskeiset asetukset
| Asetus | Arvo |
|---|---|
Asennushakemisto | `C:\Program Files\Microsoft SQL Server\`
Instanssinimi | `SQLExpress`
Instanssi-ID | `SQLEXPRESS`
Aakkostus| `Finnish_Swedish_CI_AS`
Autentikaatio | Seka-autentikaatio (mixed mode), pääkäyttäjä koneen admin-tunnus
SA:n salasana | Q2werty
Datahakemisto | `C:\Program Files\Microsoft SQL Server\MSSQL15.SQLEXPRESS\MSSQL\Data`
Lokihakemisto | `C:\Program Files\Microsoft SQL Server\MSSQL15.SQLEXPRESS\MSSQL\Data`
Varmistushakemisto | `C:\Program Files\Microsoft SQL Server\MSSQL15.SQLEXPRESS\MSSQL\Backup`

Tietokannan hallintajärjestelmälle annettiin oikeudet levynhuoltoon ja R-kieli poistettiin käytöstä. Filestream otettiin käyttöön ja sallittiin siihen liittyvät etäyhteydet. Muutoin käytettiin oletusasetuksia.

## Palomuuri
SQL Server instanssi tarvitsee liikenteen sallimisen sen käyttämään TCP-porttiin. Jokaisella instanssilla on oma portti. Ensimmäisen instanssin porttinumero on `1433` windows Defender palomuuriin luotiin sääntö `SQL Server default instance`

# SQL Server Management Studio (SSMS)
Graafinen hallintatyökalu asennettiin seuraavaan hakemistoon: `C:\Program Files (x86)\Microsoft SQL Server Management Studio 18`

## Asetusmuutokset
sovelluskehitystä varten sallitaan tietokannan rakenteiden muuttaminen siten, että dataa sisältävä taulu voidaan tuhota. Asetus löytyy `Tools`-valikosta valinnasta `Options`.

![SQL Server Management Studio Designer Options](https://github.com/TinoCederholm/Tietokannat/blob/main/DocsPics/Ssms_3cIBoO8s2e.png)

Poistetaan valinta kohdasta `Prevent saving changes that require table re-creation`