
#Iterationsplan 4, vecka 7
##Huvudmål för iterationen
Fastställande av mjukvaruarkitekur dokumenterad i källkod och systemdesign
Skicka teknisk dokumentation till Emil och presentera den tekniska lösningen
Elaboration Major Milestone

##Övriga viktiga uppgifter
Alla tekniska risker undanröjda
Rutiner för testning fastställda
Projektet uppskattas att vara genomförbart med bakgrund av den fastställda mjukvaruarkitekturen.
Skicka material till referentgrupp för Elaboration

##Sprint-backlog

Vi använder oss av Github-issues och Waffle.io för springplanering.

Uppgifter vi arbetar med under iteration 4: https://github.com/issues?utf8=✓&q=is%3Aopen+is%3Aissue+user%3AVisualisering+milestone%3A%22Iteration+4%22


Här finns en sammanställning av [issues](https://github.com/issues?utf8=✓&q=is%3Aopen+is%3Aissue+user%3AVisualisering+) (product backlog) och här finns KANBAN-boards för projektet: [backend](https://waffle.io/Visualisering/Visualisering-backend), [frontend](https://waffle.io/Visualisering/Visualisering-frontend) och [övergripande uppgifter](https://waffle.io/Visualisering/Visualisering).

### Tidsrapportering
Tidsrapportera [här] (https://docs.google.com/spreadsheets/d/1xyYbHxqqhIzyLSaL2UUND38EUP5CPvu2KurOmY77YWQ/edit#gid=0)!


Tester

Kravnr	Testfall	Indata	Utfall	Godkänt datum	Testare


### Uppföljning av iterationen
Antal issues avklarade: 

Vilka issues flyttas fram till nästa iteration:  

Total tid för iterationen:

Total tid lagd i projektet:

| Kravnr | Testfall | Indata | Utfall | Godkänt datum |Testare|
|----|----------------------|---------|-----------|--------|---------|
|1|6 Validera Commit objekt|En User, timestamp, organisation, code |Ett validerat commitobjekt med egenskaper av rätt typ|17/2|JS |
|1|6 Validera Commit objekt|timestamp, organisation, code |Error: saknar objekt|17/2|JS |
|1|6 Validera Commit objekt|En User, organisation, code |Error: saknar timestamp|17/2|JS |
|1|6 Validera Commit objekt|En User, timestamp, code |Error: saknar organtisation|17/2|JS |
|1|6 Validera Commit objekt|En User, timestamp, organisation|Error: saknar code|17/2|JS |
|1|6 Validera Commit objekt|En User av typen string|Error: User ska vara av typen objekt|17/2|JS |




