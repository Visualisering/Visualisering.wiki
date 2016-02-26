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

### Att göra vecka 5

### Sprint-backlog
Vi använder oss av Github-issues och Waffle.io för sprintplanering. Här finns en sammanställning av [issues](https://github.com/issues?utf8=✓&q=is%3Aopen+is%3Aissue+user%3AVisualisering+) och här finns KANBAN-boards för projektet: [backend](https://waffle.io/Visualisering/Visualisering-backend) och [frontend](https://waffle.io/Visualisering/Visualisering).
### Tidsrapportering
Tidsrapportera [här] (https://docs.google.com/spreadsheets/d/1xyYbHxqqhIzyLSaL2UUND38EUP5CPvu2KurOmY77YWQ/edit#gid=0)!

### Tester iteration 2

| Kravnr | Testfall | Testmetod | Indata | Utfall | Godkänt datum |Testare|
|----|----------------------|---|---------|-----------|--------|---------|
|1|Endpoint Github commits|url + studentens användarnamn|enhetstest|data i form av commits per användarnamn|4/12 |JC |
|1|Plocka ut kod från commits|url från ovanstående testfall|---|data i form av kod|4/12|JC|
|1|Endpoint Open Street maps |url + position|enhetstest|responskod 200, data i form av JSON |4/12|AI|
|1|Validera positionsdata|respons från ovanstående testfall|enhetstest|data i form av latitud och longitud per studentobjekt|4/12|AI|
|4|Rendera position på jordglob|lat + long|användartest|jordgloben plottar ut positionerna på någorlunda rätt plats|4/12|RK|
|4|Position blir svagare ju äldre commit är|timestamp|användartest|äldre commits är svagare än nyare|4/12 |RK|

## Uppföljning iteration 2
Antal uppgifter avklarade:
Total tid lagd i iterationen:
Viktiga uppgifter som skjuts till nästa iteration: