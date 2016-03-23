
#Iterationsplan 4, vecka 7
##Huvudmål för iterationen
Fastställande av mjukvaruarkitekur dokumenterad i källkod och systemdesign
Elaboration Major Milestone

##Övriga viktiga uppgifter
Alla tekniska risker undanröjda
Rutiner för testning fastställda
Projektet uppskattas att vara genomförbart med bakgrund av den fastställda mjukvaruarkitekturen.
Skicka material till referentgrupp för Elaboration

##Sprint-backlog
Vi använder oss av Github-issues och Waffle.io för sprintplanering. I varje issue finns ansvarig person och beräknad tid angiven. För att se denna iterations uppgifter finns en sammanställning av issues [här]  (https://github.com/issues?utf8=✓&q=is%3Aopen+is%3Aissue+user%3AVisualisering+milestone%3A%22Iteration+4%22).

Det finns också KANBAN-boards för projektet: [backend](https://waffle.io/Visualisering/Visualisering-backend), [frontend](https://waffle.io/Visualisering/Visualisering-frontend) och [övergripande uppgifter](https://waffle.io/Visualisering/Visualisering). För detaljerad tidsåtgång under iterationen, se [tidsrapporteringen](https://docs.google.com/spreadsheets/d/1xyYbHxqqhIzyLSaL2UUND38EUP5CPvu2KurOmY77YWQ/edit#gid=0)!.

## Uppföljning av iterationen  
- Antal issues avklarade: 18  
- Total tid för iterationen: 109,5h  
- Total tid lagd i projektet: 371,25h  
  
### Tester utförda under iteration 4  

| Kravnr | Testfall | Testmetod |Indata | Utfall | Godkänt datum |Testare|
|----|----------------------|---|---------|-----------|--------|---------|
|1|6 Validera Commit objekt|enhetstest|En User, timestamp, organisation, code |Ett validerat commitobjekt med egenskaper av rätt typ|17/2|JS |
|1|6 Validera Commit objekt|enhetstest|timestamp, organisation, code |Error: saknar objekt|17/2|JS |
|1|6 Validera Commit objekt|enhetstest|En User, organisation, code |Error: saknar timestamp|17/2|JS |
|1|6 Validera Commit objekt|enhetstest|En User, timestamp, code |Error: saknar organtisation|17/2|JS |
|1|6 Validera Commit objekt|enhetstest|En User, timestamp, organisation|Error: saknar code|17/2|JS |
|1|6 Validera Commit objekt|enhetstest|En User av typen string|Error: User ska vara av typen objekt|17/2|JS |

