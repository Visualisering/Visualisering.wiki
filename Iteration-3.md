# Iterationsplan 3, vecka 6

## Huvudmål för iterationen
- Att implementera dataflödet mellan back-end och front-end samt fastställa och dokumentera en mjukvaruarkitektur/systemdesign.
- Att genomföra en peer-review för grupp 1
- Ta till oss feedback från referentgrupp

## Övriga viktiga uppgifter
- Kontinuerligt arbete med dokumentation
- Kontinuerligt arbete med tester och testrapportering

### Sprint-backlog
Vi använder oss av Github-issues och Waffle.io för sprintplanering. I varje issue finns ansvarig person och beräknad tid angiven. För att se denna iterations uppgifter finns en sammanställning av issues [här]  (https://github.com/issues?utf8=✓&q=is%3Aopen+is%3Aissue+user%3AVisualisering+milestone%3A%22Iteration+3%22).

Det finns också KANBAN-boards för projektet: [backend](https://waffle.io/Visualisering/Visualisering-backend), [frontend](https://waffle.io/Visualisering/Visualisering-frontend) och [övergripande uppgifter](https://waffle.io/Visualisering/Visualisering). För detaljerad tidsåtgång under iterationen, se [tidsrapporteringen](https://docs.google.com/spreadsheets/d/1xyYbHxqqhIzyLSaL2UUND38EUP5CPvu2KurOmY77YWQ/edit#gid=0).

### Tester iteration 3

| Kravnr | Testfall | Testmetod | Indata | Utfall | Godkänt datum |Testare|
|----|----------------------|----|---------|-----------|--------|---------|
|1|1,2,3,4 Flödet hämta studenter, hämta position, spara som user objekt|Integrationstest|Jsonfil med studenter|Jsonfil med users|12/2|JS |
|1|1,2,3,4 Skapa user objekt|enhetstest|anv namn, stad, position|Validerat user objekt|11/2|JS |
|1|1,2,3,4 Läsa studenter från fil|enhetstest|Json-fil|4 objekt|11/2|JS |
|1|9 Skapa websockets|enhetstest, integrationstest|Json-objekt med lat/long|200 response|11/2|AI|


### Uppföljning av iterationen
- Antal issues avklarade: 16
- Total tid för iterationen: 48,75h
- Total tid lagd i projektet: 179,25h