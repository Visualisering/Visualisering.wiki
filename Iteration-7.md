### Iteration 7

| Kravnr | Testfall | Testmetod | Indata | Utfall | Godkänt datum |Testare|
|----|----------------------|---|---------|-----------|--------|---------|
|1|1-4 | automatiserat test, kör npm test |en existerande students användarnamn|returnerar studentens stad| 8/3 2016 | AI |
|1|1-4 | automatiserat test, kör npm test |en stad|returnerar latitud och longitud för den staden| 7/3 2016 | AI |
|1|1-4 | automatiserat test, kör npm test |en icke existerande students användarnamn|returnerar defaultvärde från settingsfilen| 7/3 2016 | JS |
|1|1-4 | automatiserat test, kör npm test |en icke existerande stad|returnerar defaultvärde från settingsfilen| 8/3 2016 | JS |
|1|5-7 | automatiserat test, kör npm test |getrequest till github api med repoägare och reponamn|ska returnera ett object med all commits från det specifika repot| 9/3 2016 | JLC |
|1|5-7 | automatiserat test, kör npm test |getrequest till github api med repoägare och reponamn shanummer|ska returnera ett object information om en specifik commit| 9/3 2016 | JLC |