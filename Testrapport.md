### Krav att testa 
1. Hämta ut data från api:er.
2. Skicka upp data från server till klient via websockets.
3. Hämta data på klient från server via websockets.
4. Visualisera en jordglob och rendera ut positioner.
5. Visualisera kodbitar från commits.
6. Data ska hämtas från server och renderas i klienten utan några synbara reloads.


### Backend
| Kravnr | Testfall | Indata | Utfall | Godkänt datum |Testare|
|----|----------------------|---------|-----------|--------|---------|
|1|Endpoint JSON-fil med studentobjekt|url|responskod 200, data i form av JSON| | |
|1|Validera studentdata |respons från ovanstående testfall|varje studentobjekt ska ha ett användarnamn och position| | |
|1|Endpoint Open Street maps |url + position|responskod 200, data i form av JSON | |
|1|Validera positionsdata|respons från ovanstående testfall|data i form av latitud och longitud per studentobjekt| |
|1|Endpoint Github commits|url + studentens användarnamn|data i form av commits per användarnamn| |
|1|Validera commitdata|respons från ovanstående testfall|varje commit ska ha timestamp och url till commitad fil| |
|1|Plocka ut kod från commits|url från ovanstående testfall|data i form av kod| |
|2|Spara data i ett commitobject|url från ovanstående testfall|egenskaper: lat, long, kod, timestamp| |
|2|Pusha data till klient|socket.io|klienten får data med jämna intervall| |

### Frontend
| Kravnr | Testfall | Indata | Utfall | Godkänt datum |Testare|
|----|----------------------|---------|-----------|--------|---------|
|3|Ta emot data från servern|socket.io|data uppdateras med jämna intervall| | |
|3|Ta emot data från servern|socket.io|data innehåller tillräckligt många commits| | |
|4|Plocka ut lat och long|data från server|data innehåller lat och long och att de är i giltigt format| | |
|4|Rendera position på jordglob|lat + long|jordgloben plottar ut positionerna på någorlunda rätt plats| | |
|4|position blir svagare ju äldre commit är|timestamp|äldre commits är svagare än nyare| | |
|5|Potentiellt skadlig kod oskadligörs|commitkod|"escapad" kod som inte körs| | |

### Övergripande
| Kravnr | Testfall | Indata | Utfall | Godkänt datum |Testare|
|----|----------------------|---------|-----------|--------|---------|
|6|Inga synliga reloads i kommunikation mellan klient och server||| | |
