# Iterationsplan 2, vecka 5
## Mål för iterationen

- Handledarmöte med presentation av förra veckans arbete, iterationsplan och tidsrapporter.
- Vision godkäns och signeras av kund
- Implementationen fortsätter, fokusera på att undersöka teknisk storlek och genomförbarhet, undersök en möjligt mjukvaruarkitektur
- Testspecifikation påbörjas
- Systemtest och testrapport
- Leverans till kund
- Kontinuerligt arbete med dokumentation (kravspecifikation, projektplan, risklista, tidsrapporter)
- Iterationsplan

#### Inception Major Milestone
- Vision signerad av kund och alla projektintressenter är överrens
- Stora tekniska risker undanröjda
- Projektet verkar i storlek/tid uppskattas att vara genomförbart med tillgängliga resurser
- Skicka material till referentgrupp för Inception
- Presentation Inception

### Att göra iteration 2

### Sprint-backlog
Vi använder oss av Github-issues och Waffle.io för sprintplanering. I varje issue finns ansvarig person och beräknad tid angiven. För att se denna iterations uppgifter finns en sammanställning av issues [här]  (https://github.com/issues?utf8=✓&q=is%3Aopen+is%3Aissue+user%3AVisualisering+milestone%3A%22Iteration+2%22).

Det finns också KANBAN-boards för projektet: [backend](https://waffle.io/Visualisering/Visualisering-backend), [frontend](https://waffle.io/Visualisering/Visualisering-frontend) och [övergripande uppgifter](https://waffle.io/Visualisering/Visualisering). För detaljerad tidsåtgång under iterationen, se [tidsrapporteringen](https://docs.google.com/spreadsheets/d/1xyYbHxqqhIzyLSaL2UUND38EUP5CPvu2KurOmY77YWQ/edit#gid=0).


### Tester iteration 2

| Kravnr | Testfall | Testmetod | Indata | Utfall | Godkänt datum |Testare|
|----|----------------------|---|---------|-----------|--------|---------|
|1|Endpoint Github commits|enhetstest|url + studentens användarnamn|data i form av commits per användarnamn|4/2 |JC |
|1|Plocka ut kod från commits|---|url från ovanstående testfall|data i form av kod|4/2|JC|
|1|Endpoint Open Street maps |enhetstest|url + position|responskod 200, data i form av JSON |4/2|AI|
|1|Validera positionsdata||enhetstestrespons från ovanstående testfall|data i form av latitud och longitud per studentobjekt|4/2|AI|
|4|Rendera position på jordglob|användartest|lat + long|jordgloben plottar ut positionerna på någorlunda rätt plats|4/2|RK|
|4|Position blir svagare ju äldre commit är|användartest|timestamp|äldre commits är svagare än nyare|4/2 |RK|

### Uppföljning av iterationen
- Antal issues avklarade: 
- Följande issues flyttas fram:
- Total tid för iterationen:
- Total tid lagd i projektet:
