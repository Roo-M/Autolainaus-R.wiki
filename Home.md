# Projektin alkutoimet
Projektin aluksi luodaan repositorioon virtuaaliympäristö komennolla `python -m venv venv`. Ympäristö aktivoidaan venv\scripts-hakemistosta komennolla `.\Activate.ps1`. Aktivoinnin jälkeen varmistetaan, että käytetään venv:n python tulkkia. Sen varmistamiseksi voi luoda Python-tiedoston, jolloin tulkki ja sen versiotiedot näkyvät Visual Studio Coden tilarivillä.

>💡 Jos et saa skriptiä suoritettua, muuta koneen asetuksia niin, että skriptien suorittaminen on sallittua. Se tehdään pääkäyttäjänä Powershell-ikkunassa komennolla `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`. Komento tarvitsee antaa vain kerran. Komento muokkaa Windows-ryhmäkäytäntöä (Group Policy) joka oletuksena estää Powershell-skrtiptien suorittamisen työasemassa. Windows-palvelimissa saa oletuksena suorittaa PS-skriptejä.


Virtuaaliympäristön luonnin jälkeen päivitetään pakettienhallintasovellus **pip** komennolla `python -m pip install --upgrade pip`

Kun pakettien hallinta on päivitetty asennetaan **PySide6**:n kirjastot komennolla `pip install PySide6`. Uusien kirjastojen latauksen jälkeen päivitetään `requirements.txt`-tiedosto komennolla `pip freeze > requirements.txt`. Muut sovelluskehittäjät voivat tämän jälkeen päivittää oman repositorionsa riippuvuudet komennolla `pip install -r requirements.txt`