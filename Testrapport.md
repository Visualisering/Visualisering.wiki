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
|1|Endpoint JSON-fil med studentobjekt|url|Responskod 200, data i form av JSON| | |
|1|Validera studentdata |respons från ovanstående testfall|Varje studentobjekt ska ha ett användarnamn och position| | |
|1|Endpoint Open Street maps |url + position|Responskod 200, data i form av JSON | |
|1|Validera positionsdata|respons från ovanstående testfall|data i form av latitud och longitud | |

