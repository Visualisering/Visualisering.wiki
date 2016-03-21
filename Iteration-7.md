# Iteration 7, vecka 10
##Huvudmål för iterationen
- Fortsätta jobba med vyer.  
- Hämta data från github via get-requests som komplement till webhooks

##Övriga viktiga uppgifter
- Utvärdera feedback från elaboration

##Sprint-backlog

Vi använder oss av Github-issues och Waffle.io för springplanering.

Uppgifter vi arbetar med under iteration 7: https://github.com/issues?utf8=✓&q=is%3Aopen+is%3Aissue+user%3AVisualisering+milestone%3A%22Iteration+7%22


Här finns en sammanställning av [issues](https://github.com/issues?utf8=✓&q=is%3Aopen+is%3Aissue+user%3AVisualisering+) (product backlog) och här finns KANBAN-boards för projektet: [backend](https://waffle.io/Visualisering/Visualisering-backend), [frontend](https://waffle.io/Visualisering/Visualisering-frontend) och [övergripande uppgifter](https://waffle.io/Visualisering/Visualisering).

### Tidsrapportering
Tidsrapportera [här] (https://docs.google.com/spreadsheets/d/1xyYbHxqqhIzyLSaL2UUND38EUP5CPvu2KurOmY77YWQ/edit#gid=0)!

### Uppföljning av iterationen
Antal issues avklarade: 

Följande issues flyttas fram:

Total tid för iterationen:

Total tid lagd i projektet:


| Kravnr | Testfall | Testmetod | Indata | Utfall | Godkänt datum |Testare|
|----|----------------------|---|---------|-----------|--------|---------|
|1|1-4 | automatiserat test, kör npm test |en existerande students användarnamn|returnerar studentens stad| 8/3 2016 | AI |
|1|1-4 | automatiserat test, kör npm test |en stad|returnerar latitud och longitud för den staden| 7/3 2016 | AI |
|1|1-4 | automatiserat test, kör npm test |en icke existerande students användarnamn|returnerar defaultvärde från settingsfilen| 7/3 2016 | JS |
|1|1-4 | automatiserat test, kör npm test |en icke existerande stad|returnerar defaultvärde från settingsfilen| 8/3 2016 | JS |
|1|5-7 | automatiserat test, kör npm test |getrequest till github api med repoägare och reponamn|ska returnera ett object med all commits från det specifika repot| 9/3 2016 | JLC |
|1|5-7 | automatiserat test, kör npm test |getrequest till github api med repoägare och reponamn shanummer|ska returnera ett object information om en specifik commit| 9/3 2016 | JLC |