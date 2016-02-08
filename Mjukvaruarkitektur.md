## Arbete pågår. Dokumentet är ännu inte godkännt

### Dokumentets syfte

Syftet med mjukvaruarkitekturen är strukturera mjukvaran så att kraven enkelt kan implementeras och att visa på strukturens konsekvenser. För att göra detta så väljer man ut ett fåtal krav och implementerar dessa enligt den bestämda strukturen, dessa utvalda krav brukar kallas för “arkitekturellt signifikanta krav”. Att välja dessa krav är inte så lätt, man bör särskilt beakta kvalitetskrav och man skall ha med krav som behandlar alla delar av den valda strukturen. Målet är att övrig funktionalitet “enkelt” skall kunna implementeras givet strukturen och de implementerade arkitekturellt signifikanta kraven.
Dokumentationsmässigt så består arkitekturen av:

Lista arkitekturellt signifikanta krav och motivera varför just dessa krav valdes
Beskrivning av vald struktur och hur de arkitekturellt signifikanta kraven implementerats mha strukturen. Beskrivs med text, klass- och interaktionsdiagram. Här kan det också vara viktigt att inte bara beskriva logiskt, utan även vart filer ska placeras, vilka api:er/bibliotek/komponenter som ska användas. Målet är att en ny utvecklare snabbt ska komma in på banan och kunna börja implementera nya features på ett bra sätt.
Strukturens konsekvenser, vilka är strukturens fördelar, vilka är dess nackdelar.
Det är viktigt att alla kan förstå den valda arkitekturen och att man inte känner någon oro för att något eller några viktiga krav ej går att implementera utan att förändra strukturen. Att ha en implementerad, testad och levererad arkitektur är ett krav för att få avsluta elaboration fasen.

---
## Övergripande

Projektet innebär två separata delprojekt. Ett för backend och ett för frontend. Detta för att underlätta arbetet med att bygga modulära och anpassningsbara system.


### Frontend

#### Arkitekturellt signifikanta krav
- Open source
    - Ställer krav på val av projektets komponenter
- Javascript
	

#### Bibliotek
- React
- Redux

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


### Backend

#### Akritekturellt signifikanta krav
- Node
- Enkelt att bygga komponenter
- Enkelt att vidare utveckla
- Modulärt
	Att direkt undersöka ett modulärt system underlättar stort för projektet.

#### Bibliotek

