# Käsitemalli
Tietokannan käsitemalli (ER-kaavio) on seuraava:

![Autolainaussovelluksen käsitemalli](https://github.com/Roo-M/Autolainaus-R/blob/development/docs/pictures/AutolainausArchitect.png)

Tietokanta koostuu kahdesta pääkäsitteestä `lainaaja` ja `auto`. Välittävänä käsitteenä toimii `lainaus` joka yhdistää käsitteet toisiinsa 1-moneen-relaatiolla. Käsitemallia luetaan sanallisesti: "Yhdellä lainaajalla on monta lainausta ja autolla on monta lainausta" Lainaustapahtumassa `lainaus` voi olla kerrallaan vain yksi `lainaaja` ja yksi `auto`. Auto-tauluun on myöhemmin lisätty sarake `henkilomaara`, jonka tietotyyppi on `INT`.

# Tietokannan hallintajärjestelmä

Sovelluksen tietokannaksi on ennalta valittu **PostgreSQL**. Hallinta tapahtuu **PG-Admin**-ohjelman avulla.

Jos sitä ei ole, tässä hyvä ohje: https://www.w3schools.com/postgresql/postgresql_install.php
> 💡 Jos SQL Power Architect -ohjelma hukkaa tietokanta-ajureita, poista `pl.ini`-tiedosto ja käynnistä ohjelma uudelleen. Tiedosto on käyttäjän profiilipolussa esim. `C:\Users\MikaVainio\pl.ini`. Polkumääritys löytyy ohjelman valikosta: `File - User Preferences - General`

Asennuksen asetukset:
```
Installation Directory: Q:\koodaus_koulu\PostgreSQL\17
Server Installation Directory: Q:\koodaus_koulu\PostgreSQL\17
Data Directory: Q:\koodaus_koulu\PostgreSQL\17\data
Database Port: 5432
Database Superuser: postgres
Operating System Account: NT AUTHORITY\NetworkService
Database Service: postgresql-x64-17
Command Line Tools Installation Directory: Q:\koodaus_koulu\PostgreSQL\17
pgAdmin4 Installation Directory: Q:\koodaus_koulu\PostgreSQL\17\pgAdmin 4
Stack Builder Installation Directory: Q:\koodaus_koulu\PostgreSQL\17
Installation Log: C:\Users\Roo\AppData\Local\Temp\install-postgresql.log
```