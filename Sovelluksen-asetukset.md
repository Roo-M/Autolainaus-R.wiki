 # Sovellusasetukset
Ohjelman asetuksia ei tallenneta ohjelmakoodiin, vaan ne löytyvät erillisestä asetustiedostosta `settings.json`. Ohjelmaan luodaan oma lomake (sivu), jonka kautta asetukset syötetään. Ne muutetaan ohjelmallisesti Python-sanakirjaksi:

```python
asetuksetDict = {
    'server': 'autolaina.raseko.fi',
    'port': 5432,
    'database': 'autolainaus',
    'userName': "postgres",
    'password': "Qwerty"
    }
```
Koodikatkelmassa on joitakin tietokantaan liittyviä asetuksia Python-sanakirjana. Kun tiedot tallennetaan levylle, **JSON** on kätevä esitystapa. Sanakirja voidaan muuntaa JSON-objektiksi `json`-kirjaston avulla komennolla `asetuksetJson = json.dumps(asetuksetDict)`.
> 💡 Pythonin JSON-kirjastosta löytyy myös `load()`- ja `dump()`-metodit. Niille annetaan parameriksi käsiteltävän tiedoston nimi.

Levylle kirjoittamisessa kannattaa hyödyntää `with`-rakennetta. Se huolehtii tiedoston sulkemisesta ja muistin vapauttamisesta tallennusoperaation jälkeen:
```python
# Kirjoitetaan asetukset tiedostoon ja luodaan se tarvittaessa
with open('asetukset.json','wt') as settingsFile:
    settingsFile.write(asetuksetJson)
    print("Asetukset tallennettu")
...
# Luetaan asetukset tiedostosta Python-sanakirjaan
asetuksetDict = {}
with open('asetukset.json','rt') as settingsFile:
    rawSettings = settingsFile.read()
    asetuksetDict = json.loads(rawSettings)
```
Komennolla `json.loads()` muunnetaan JSON-pohjainen data takaisin Python-sanakirjaksi.