# Testspecifikation

**Syfte**<br>
Testspecifikationen skapar riktlinjer för vilka aspekter av applikationen som ska testas. Specifikationen är främst avsedd för projektledare, utvecklare och testare. I vissa fall kan det vara lämpligt att visa delar av testspecifikationen för kund i syfte att fastställa önskat slutresultat.

**Fokus**<br>
Då applikationen kommer rulla via ett webbgränssnitt helt utan interaktion från användare kommer fokus att ligga på att testa kommunikationen mellan klient, server och övriga API:er,  prestanda och att applikationen trots frånfälle av internet eller serverproblem fungerar visuellt. Även validering av in-och utdata kommer att testas så det inte är möjligt att skicka skadlig kod mellan klient, server och via API:er.

**Prestanda**<br>
Visuellt ska det upplevas att den data som renderas på skärmen kommer i ett ständigt flöde. Det är viktigt att sidan inte behöver laddas om och att datahämtning på servern är helt färdig innan uppdaterad data levereras till klienten.

Appliktionen ska köras via ett webbgränssnitt och kommer följande miljöer att testas:<br>
Chrome v 27<br>
Safari v 6.0.5<br>
Firefox v 22<br>
IE v 10.0.6<br>
Opera v 12.15<br>

**Primärt flöde**<br>
1. Applikationen hämtar information om studenter från JSON-fil.<br>
2. Utifrån den enskilde studentens platsdata hämtas latitud och longitud från Open Street map.<br>
3. Utifrån den enskilde studentens användarnamn hämtas det senaste dygnets commits från github.<br>
4. Utifrån den data som returneras från Github hämtas commitkod från samma källa.<br>
5. Via websockets pushas data, samlad per commit, till klient.<br>
6. Klienten renderar ut commitens position på en jordglob.<br>
7. Klienten renderar ut commitkod som mindre kodblock i textform.<br>

**Alternativt flöde**<br>
1. Serverkontakt med olika Api:er ligger nere, varpå data inte kan uppdateras.<br>
2. Kontakten mellan klient och skolans server ligger nere, varpå data inte kan uppdateras.<br>
3. Klienten är offline.<br>

**Krav att testa **<br>
1. Hämta ut data från api:er.
2. Skicka upp data från server till klient via websockets.
3. Hämta data på klient från server via websockets.
4. Visualisera en jordglob och rendera ut positioner.
5. Visualisera kodbitar från commits.
6. Data ska hämtas från server och renderas i klienten utan några synbara reloads.

**Testprocedurer**<br>
Utvecklingen sker enligt ett testdrivet mönster. Automatiska tester körs med hjälp av Travis vid commits till Github. Kodtester skrivs med hjälp av Mocha, Chai och Expect. 

_Enhetstester:_<br>
Används för att testa modeller. Modeller implementeras enligt ett testdrivet kodmönster för att säkerställa validering av modellens egenskaper. Buggar åtgärdas direkt av utvecklaren. Saknas möjlighet att åtgärda buggen direkt ska buggkommentar skrivas i samband med commit till Github. Efter slutfört test med önskat resultat ska testfallet godkännas och signeras i testdokumentationen.

Ex. att en student måste ha användarnamn och position.

_Funktionstester:_<br>
Används framförallt i samband med controllers och vyer för att testa applikationens beteendekrav. De säkerställer att sammankopplade enheter interagerar på ett korrekt sätt och i rätt ordning. Buggar åtgärdas direkt av utvecklaren. Saknas möjlighet att åtgärda buggen direkt ska buggkommentar skrivas i samband med commit till Github. Efter slutfört test med önskat resultat ska testfallet godkännas och signeras i testdokumentationen.

Ex. För att kunna leverera commitens position måste studendata först hämtas från modellen student för att sedan används för att hämta latitud och longitud. 

_Integrationstester:_<br>
Används för att testa hela applikationens flöde. Främst testas interaktionen mellan klient och server, men också prestandakrav och miljökrav.







