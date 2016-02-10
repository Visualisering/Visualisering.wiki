## Kravspecifikation

### Begränsningar

* Integritet - vad kan vi använda när vi hämtar information från Github
* Åtkomst - vad kan vi komma åt, och hur
* Bibliotek - vad kan vi använda oss av för bibliotek för att visualisera data
* Egna begränsningar - nya tekniker

### Projektkrav

* Det finns stora krav på dokumentation (i brist på bättre beskrivning…)
* Webbaserat - Ska i framtiden visas upp på TV-skärmar, men finnas på webben nu.
* Struktur - Modulbaserat.
* Det ska gå att köra på flera skärmar samtidigt med olika innehåll på olika skärmar.
* Open source

### Kvalitetskrav

* Open source - Det ska vara kodat, kommenterat etc så att det ska fungera som open source
* Prestanda - Moderna webbläsare, bakåtkompabilitet är inte högprioriterat. Ska inte lagga eller ladda om.
* Användarvänlighet - Kommer i första hand användas av tekniskt kunniga personer
* Säkerhet - Inga formulär, etc som kan utnyttjas.

### Funktionella krav

* Lättillgängligt - Funka på webbläsare/större skärmar (viss responsivitet)
* Man ska kunna välja vilka visualiseringar som ska användas, tex vilken Github-data som ska visualiseras
* Eventuellt använda api:er från andra tjänster som Linnéuniversitetet utnyttjar, tex slack

### Baskrav

* Hämta information från tjänster som skolan använder
* Man ska kunna välja vilken information som ska användas
* Man ska kunna välja på vilket sätt informationen ska visualiseras
* Fungera i helskärmsläge
* Visuellt snyggt (Ledord: flashigt, iögonfallande)

## Kravlista

| ID | Namn           | Grund för (id) | Status   | Beskrivning                                        | Testfall | Prio  | Förkrav(id) | Skrivet av        |   |
|----|----------------|----------------|----------|----------------------------------------------------|----------|-------|-------------|-------------------|---|
| 1  | API:användning | 2              | Påbörjad | Hämta data från API:er                             |          | Hög   |             | Sonny Kjellberg   |   |
| 2  | Skicka data    | 3              | Påbörjad | Skicka data från server till klient                |          | Hög   | 1           | Johanna Szepanski |   |
| 3  | Hämta data     | 4, 5, 6        |          | Hämta data på klient från server                   |          | Hög   | 2           | Johanna Szepanski |   |
| 4  | Jordglob       |                | Påbörjad | Visualisera en jordglob och rendera positioner     |          | Medel | 3           | Johanna Szepanski |   |
| 5  | Kodbitar       |                |          | Visualisera kodbitar från commits                  |          | Medel | 3           | Johanna Szepanski |   |
| 6  | Rendering      |                |          | Rendera data på klienten utan synbara omladdningar |          | Medel | 3           | Johanna Szepanski |   |
| 7  | Extern konfigurering |                |          | Inställningar skall lyftas ut till en extern fil |          | Medel |            | Robin Karlsson |   |
|    |                |                |          |                                                    |          |       |             |                   |   |

**Förtydligande av kravlistan:**
* Grund för - Kravet behöver vara färdigt för att följande krav ska kunna uppfyllas
* Testfall - Testfalls-Id kopplade till kravet
* Förkrav - Vilka krav behöver vara uppfyllda för att detta krav ska kunna uppfyllas


