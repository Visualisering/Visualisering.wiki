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
* Eventuellt använda api:er från andra tjänster som Linnéuniversitetet utnyttjar, tex slack (“disabled by admin” - * * Johan eller Mats kanske kan häva detta)?

## Kravlista

[Krav](https://docs.google.com/spreadsheets/d/1dqX78zpwEnptw1vnt57rSyeGXkYrX-IyZ-QMEG2V2uI/edit?usp=drive_web)

**Förtydligande av kravlistan:**
* Grund för - Kravet behöver vara färdigt för att följande krav ska kunna uppfyllas
* Testfall - Testfalls-Id kopplade till kravet
* Förkrav - Vilka krav behöver vara uppfyllda för att detta krav ska kunna uppfyllas

## Baskrav

* Hämta information från tjänster som skolan använder
* Man ska kunna välja vilken information som ska användas
* Man ska kunna välja på vilket sätt informationen ska visualiseras
* Fungera i helskärmsläge
* Visuellt snyggt (Ledord: flashigt, iögonfallande)
