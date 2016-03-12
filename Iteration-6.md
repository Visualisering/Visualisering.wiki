# Iteration 6
##Huvudmål för iterationen:
Koppla dataflöde från github till websockets.
Koppla websockets till frontend.
Jobba med vyer.


##Sprint-backlog

Vi använder oss av Github-issues och Waffle.io för springplanering.

Uppgifter vi arbetar med under iteration 6: https://github.com/issues?utf8=✓&q=is%3Aopen+is%3Aissue+user%3AVisualisering+milestone%3A%22Iteration+6%22


Här finns en sammanställning av [issues](https://github.com/issues?utf8=✓&q=is%3Aopen+is%3Aissue+user%3AVisualisering+) (product backlog) och här finns KANBAN-boards för projektet: [backend](https://waffle.io/Visualisering/Visualisering-backend), [frontend](https://waffle.io/Visualisering/Visualisering-frontend) och [övergripande uppgifter](https://waffle.io/Visualisering/Visualisering).

### Tidsrapportering
Tidsrapportera [här] (https://docs.google.com/spreadsheets/d/1xyYbHxqqhIzyLSaL2UUND38EUP5CPvu2KurOmY77YWQ/edit#gid=0)!


### Uppföljning av iterationen
Antal issues avklarade: 

Vilka issues flyttas fram till nästa iteration:  

Total tid för iterationen:

Total tid lagd i projektet:

| Kravnr | Testfall | Testmetod | Indata | Utfall | Godkänt datum |Testare|
|----|----------------------|---|---------|-----------|--------|---------|
| funktionellt 4 | 17 |  | |Pass | 25/2 2016 | Robin |
|1|1-4 | automatiserat test, kör npm test |en existerande students användarnamn|returnerar studentens stad| 8/3 2016 | AI |
|1|1-4 | automatiserat test, kör npm test |en stad|returnerar latitud och longitud för den staden| 7/3 2016 | AI |
|1|1-4 | automatiserat test, kör npm test |en icke existerande students användarnamn|returnerar defaultvärde från settingsfilen| 7/3 2016 | JS |
|1|1-4 | automatiserat test, kör npm test |en icke existerande stad|returnerar defaultvärde från settingsfilen| 8/3 2016 | JS |
|1|5-7 | automatiserat test, kör npm test |getrequest till github api med repoägare och reponamn|ska returnera ett object med all commits från det specifika repot| 9/3 2016 | JLC |
|1|5-7 | automatiserat test, kör npm test |getrequest till github api med repoägare och reponamn shanummer|ska returnera ett object information om en specifik commit| 9/3 2016 | JLC |