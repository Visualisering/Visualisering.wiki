### Krav att testa 

| ID | Namn           | Grund för (id) | Status   | Beskrivning                                        | Testfall | Prio  | Förkrav(id) | Skrivet av        |   |
|----|----------------|----------------|----------|----------------------------------------------------|----------|-------|-------------|-------------------|---|
| 1  | API:användning | 2              | Påbörjad | Hämta data från API:er                             |   1-8    | Hög   |             | Sonny Kjellberg   |   |
| 2  | Skicka data    | 3              | Påbörjad | Skicka data från server till klient                |     9    | Hög   | 1           | Johanna Szepanski |   |
| 3  | Hämta data     | 4, 5, 6        |          | Hämta data på klient från server                   |   10-11  | Hög   | 2           | Johanna Szepanski |   |
| 4  | Jordglob       |                | Påbörjad | Visualisera en jordglob och rendera positioner     |   13-14  | Medel | 3           | Johanna Szepanski |   |
| 5  | Kodbitar       |                |          | Visualisera kodbitar från commits                  |   12, 15 | Medel | 3           | Johanna Szepanski |   |
| 6  | Rendering      |                |          | Rendera data på klienten utan synbara omladdningar |     16   | Medel | 3           | Johanna Szepanski |   |


##Testfall

### Backend
| Kravnr | TestId | Testfall | Indata | Utfall | Godkänt datum |Testare|
|----|-----|----------------------|---------|-----------|--------|---------|
|1|1|Endpoint JSON-fil med studentobjekt|url|responskod 200, data i form av JSON| | |
|1|2|Validera studentdata |respons från ovanstående testfall|varje studentobjekt ska ha ett användarnamn och position| | |
|1|3|Endpoint Open Street maps |url + position|responskod 200, data i form av JSON | |
|1|4|Validera positionsdata|respons från ovanstående testfall|data i form av latitud och longitud per studentobjekt| |
|1|5|Endpoint Github commits|url + studentens användarnamn|data i form av commits per användarnamn| |
|1|6|Validera commitdata|respons från ovanstående testfall|varje commit ska ha timestamp och url till commitad fil| |
|1|7|Plocka ut kod från commits|url från ovanstående testfall|data i form av kod| |
|1|8|Spara data i ett commitobject|url från ovanstående testfall|egenskaper: lat, long, kod, timestamp| |
|2|9|Pusha data till klient|socket.io|klienten får data med jämna intervall| |

### Frontend
| Kravnr | TestId | Testfall | Indata | Utfall | Godkänt datum |Testare|
|----|-----|----------------------|---------|-----------|--------|---------|
|3|10|Ta emot data från servern|socket.io|data uppdateras med jämna intervall| | |
|3|11|Ta emot data från servern|socket.io|data innehåller tillräckligt många commits| | |
|5|12|Plocka ut lat och long|data från server|data innehåller lat och long och att de är i giltigt format| | |
|4|13|Rendera position på jordglob|lat + long|jordgloben plottar ut positionerna på någorlunda rätt plats| | |
|4|14|Position blir svagare ju äldre commit är|timestamp|äldre commits är svagare än nyare| | |
|5|15|Potentiellt skadlig kod oskadligörs|commitkod|"escapad" kod som inte körs| | |

### Övergripande
| Kravnr | TestId | Testfall | Indata | Utfall | Godkänt datum |Testare|
|----|-----|----------------------|---------|-----------|--------|---------|
|6, Kvalitetskrav 2|16|Inga synliga reloads i kommunikation mellan klient och server||| | |
