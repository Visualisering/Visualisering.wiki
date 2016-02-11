#### Arbete pågår. Dokumentet är ännu inte godkänt

## Övergripande

Projektet innebär två separata delprojekt. Ett för backend och ett för frontend. Detta för att underlätta arbetet med att bygga modulära och anpassningsbara system.

![System overview](https://dl.dropboxusercontent.com/u/2202977/iviz/overview.png)
![System overview sequence diagram](https://dl.dropboxusercontent.com/u/2202977/iviz/overview-sequence.png)


### Frontend

#### Arkitekturellt signifikanta krav
- Projektkrav #2 Struktur
    - Kundens önskan att få ett modulbaserat system ställer stora krav på strukturering.
- Kvalitetskrav #1 Open source
    - Ställer krav på val av projektets komponenter
- Kvalitetskrav # 2 Prestanda
    - Påverkar valet av teknik 
	
#### Bibliotek
- React
- Redux

#### Filstruktur

```shell
.
├── index.html
├── spec
│   ├── components
│   ├── datastores
└── src
    ├── components
    ├── datastores
    └── index.js
 ```

#### Implementation
All data ska hanteras genom en immutable datastore skriven med hjälp av bibliotektet Redux.
Data skickas in i varje React komponent som ansvarar för rendering av ett korrekt element. 
Komponenterna i sin tur kan använda olika bibliotek. Varje komponent skall vara fristående.
och placeras i "components" mappen.
En komponents eventuella inställningar ska läsas in som props och lagras i en separat fil
för inställningar.

#### Konsekvenser
Den valda strukturen främjar ett enkelt dataflöde där state hålls väldigt kontrollerat och
på så sätt underlättar arbetet med den data som systemet använder sig av. Komponenter blir
fristående och det API som exponeras blir väldigt enkelt.

Insteget för nya utvecklare blir väldigt litet då man enkelt kan komponera sina egna komponenter
och enkelt koppla upp denna mot en fristående datakälla.


### Backend

#### Arkitekturellt signifikanta krav
- Projektkrav #2 Struktur
    - Kundens önskan att få ett modulbaserat system ställer stora krav på strukturering.
- Kravlista #1 API-användning
    - Kundensönskan ställer krav på att arkitekturen underlättar utökning med nya API.
	
#### API
- Github

#### Bibliotek
- Node.js
- Express.js (fundersam på om det behövs?)
- [ws](https://www.npmjs.com/package/ws)
- Octonode
    - Githubs egna bibliotek.
    
#### Implementation
Varje extern tjänst skapas som en fristående service som hanterar ett api vi arbetar mot. 
Processors är modulspecifika dataprocesserare som har till uppgift att förbereda data så frontendens olika moduler enkelt kan efterfråga just den information som den kräver.

#### Konsekvens
Varje del av systemet blir en fristående enhet med få beroenden. Detta underlättar justering och utökning.


#### Filstruktur
```shell
.
├── app
    ├── controller
    ├── models
    ├── view
│   ├── services
│   ├── processors
│   ├── app.js
│   ├── config.js
│   └── routes.js
└── test
    ├── services
    └── processors
```