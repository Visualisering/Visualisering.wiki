[Krav att testa ](https://github.com/Visualisering/Visualisering/wiki/Kravspecifikation)

##Testfall

###Detta är en sammanställning av hela testsviten. Tanken är att denna sammanställs i slutet av projekttiden. Under varje iteration finns de löpande utförda testerna som ligger till grund för sammanställningen.

### Backend
| Kravnr | TestId | Testfall | Testmetod |Indata | Utfall | Godkänt datum |Testare|
|----|-----|------|----------------------|---------|-----------|--------|---------|
|1|1|Metoden ska returnera en stad om studenten finns|automatiserat, kör npm test |en existerande student, JSON-fil med studenter|en stad returneras|11/2, 8/3 |JS, AI|
|1|2|Metoden ska returnera en default stad om studenten inte finns| automatiserat, kör npm test|en icke existerande student, JSON-fil med studenter|default stad returneras|7/3 | JS|
|1|3|Metoden ska returnera lat och long från openstreetmap API |automatiserat, kör npm test |url till OSM + stad|positionsobjekt med lat och long|4/2, 7/3 | AI, AI|
|1|4|Metoden ska returnera en default lat och long om värdena från openstreetmap inte är korrekta|automatiserat, kör npm test |en icke existerande stad, JSON-fil med städer|default lat och long returneras| 8/3| JS|
|1|5|Getrequest mot github api ska returnera data från commits| automatiserat, kör npm test|url + reponamn + användarnamn , repon fördefinierade i repos.json|data i form av commits per repo| 29/2|JLC|
|1|6|Validera commitdata| |respons från ovanstående testfall|varje commit ska ha timestamp och url till commitad fil| |
|1|7|Plocka ut kod från commits| |url från ovanstående testfall|data i form av kod| |
|1|8|Spara data i ett commitobject| |url från ovanstående testfall|egenskaper: lat, long, kod, timestamp| |
|2|9|Pusha data till klient| |socket.io|klienten får data med jämna intervall| |

### Frontend
| Kravnr | TestId | Testfall | Testmetod | Indata | Utfall | Godkänt datum |Testare|
|----|-----|----------------------|-------|---------|-----------|--------|---------|
|3|10|Ta emot data från servern| |socket.io|data uppdateras med jämna intervall| | |
|3|11|Ta emot data från servern| |socket.io|data innehåller tillräckligt många commits| | |
|5|12|Plocka ut lat och long| |data från server|data innehåller lat och long och att de är i giltigt format| | |
|4|13|Rendera position på jordglob| |lat + long|jordgloben plottar ut positionerna på någorlunda rätt plats| | |
|4|14|Position blir svagare ju äldre commit är| |timestamp|äldre commits är svagare än nyare| | |
|5|15|Potentiellt skadlig kod oskadligörs| |commitkod|"escapad" kod som inte körs| | |
| Funktionellt 4  |17|Applikationen ska kunna köras på en skärm under längre tid utan omstart. | | | | | |

### Övergripande
| Kravnr | TestId | Testfall | Indata | Utfall | Godkänt datum |Testare|
|----|-----|----------------------|---------|-----------|--------|---------|
|6, Kvalitetskrav 2|16|Inga synliga reloads i kommunikation mellan klient och server|||| | |
