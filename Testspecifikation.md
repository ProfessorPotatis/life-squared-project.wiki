Följande dokument specificerar hur testningen i projektet kommer att gå till. Dokumentet består av en **testplan** där testverktygen och strategin för testningen presenteras och gås igenom, samt **test suits** där x antal testfall presenteras.

## Testplan
### Testverktyg
För de automatiserade testerna används:
* Testramverket **Mocha**.
* Assertion library **Chai**.
* **Istanbul** för code coverage och test reports.

### Strategi
|Nivå|Angreppssätt|Typ|Kör test|
|----|------------|---|--------|
|Unit/Enhet |Automatiserad testning, negativ testning|Automatiserad|I terminalen: npm test|
|Integration |Automatiserad testning, negativ testning|Automatiserad|I terminalen: npm test|
|System |Explorativ testning, användartester|Manuell|Manuellt|
|Acceptance/Acceptans |Test cases|Manuell|Manuellt|

#### Nivåer
Testning kommer att ske på olika nivåer; enhet, integration, system och acceptans.  
* På **enhetsnivå** testas en mindre del av källkoden, så som en funktion eller metod.
* På **integrationsnivå** testas redan testade enheter tillsammans, för att se så att de delarna fungerar ihop.
* På **systemnivå** testas hela applikationen i sin helhet.
* På **acceptansnivå** verifieras programvaran gentemot de krav som ställts upp av kunden.

#### Angreppssätt
Testning kommer att bedrivas på olika sätt; automatiserad, negativ, explorativ, användartest och med test cases.  
* **Automatiserad testning:** I de automatiserade testerna skrivs kod med hjälp av ovanstående testverktyg, för att testa funktionerna så att de fungerar som förväntat.
* **Negativ testning:** Liksom i de automatiserade testerna skrivs kod för negativ testning med hjälp av ovanstående testverktyg. I testerna används "olämplig indata" för att provocera fram felmeddelanden, för att på så sätt se så att rätt felmeddelande dyker upp vid rätt tillfälle. Exempelvis att en förväntad 404 inte blir en 200 och tvärtom.
* **Explorativ testning:** I den explorativa testningen får testaren använda systemet och logga vad hen gör. Om och när något oväntat dyker upp loggas det av testaren för att utvecklaren ska kunna få reda på vilka fel och buggar som systemet har som behöver åtgärdas.
* **Användartester:** Användartesterna låter slutanvändaren använda systemet. De problem och kommentarer användaren har med systemet skrivs ner och används för att utvärdera användarvänlighet och för att jämföra olika tillvägagångssätt.
* **Test cases:** Test cases skrivs med hjälp av de redan uppsatta kraven och testar att systemet har den förväntade funktionaliteten.

#### Code coverage
De delar av applikationen som eventuellt inte blivit testade presenteras av Istanbul coverage och test reports.


## Test suits
### Automatiserad testning
Nedanstående test suits och testfall dokumenteras med [testkoden](https://github.com/ProfessorPotatis/life-squared-project/tree/master/test).  

**OBS!** För att de automatiserade testerna ska fungera måste csrf kommenteras ut ur källkoden i router.js och respektive .hbs-fil.
* Test suit **F1** – Registrera ny användare
    * Testfall 1 - Registrering med korrekta uppgifter
    * Testfall 2 - Registrering med redan befintligt användarnamn
    * Testfall 3 - Registrering med för kort lösenord
* Test suit **F2** – Inloggning till systemet
    * Testfall 1 - Inloggning med korrekta uppgifter
    * Testfall 2 - Inloggning med felaktigt användarnamn
    * Testfall 3 - Inloggning med felaktigt lösenord
* Test suit **F3** – Utloggning ur systemet
    * Testfall 1 - Utloggning med inloggad användare
    * Testfall 2 - Utloggning med ej inloggad användare
* Test suit **F5** – Skapa ny bucketlist
    * Testfall 1 - Skapa ny bucketlist med korrekta uppgifter
    * Testfall 2 - Skapa ny bucketlist med saknade uppgifter
* Test suit **F6** – Skapa ny lifelist
    * Testfall 1 - Skapa ny lifelist med korrekta uppgifter
    * Testfall 2 - Skapa ny lifelist med saknade uppgifter

### Manuell testning
Nedanstående test suits och testfall dokumenteras närmare här i testspecifikationen.
* Test suit **F7** – Lägga till mål till bucketlist/lifelist
    * Testfall 1 - Lägg till mål med korrekta uppgifter
        * Indata - Titel: Äta glass varje dag i 365 dagar.
        * Utdata - Bucketlist/lifelist innehåller målet "Äta glass varje dag i 365 dagar".
        * Steg för steg:
            * 1. Klicka "+ Add goal".
            * 2. Använd indatan för att fylla i titeln.
            * 3. Klicka "Add".
    * Testfall 2 - Lägg till mål med saknade uppgifter
        * Indata - Titel:
        * Utdata - Fältmeddelande: "Fyll i det här fältet."
        * Steg för steg:
            * 1. Klicka "+ Add goal".
            * 2. Klicka "Add".
    * Testfall 3 - Lägg till mål från inspirationen
        * Indata - Klick på "+ Add goal" i inspirationsinlägget "Bestig Kilimanjaro", välj bucketlist/lifelist att lägga till målet på.
        * Utdata - Vald bucketlist/lifelist innehåller målet "Bestig Kilimanjaro".
        * Steg för steg:
            * 1. I menyn klicka på "Inspiration".
            * 2. I select-listan välj lista.
            * 3. Hovra över "Bestig Kilimanjaro".
            * 4. Klicka på "+ Add goal".
            * 5. Klicka "Klar".
* Test suit **F8** – Sätta deadline på bucketlist/lifelist
    * Testfall 1 - Sätt deadline med korrekt format
        * Indata - Datum: 2017-06-06
        * Utdata - Flashmeddelande: "The deadline was saved successfully."
        * Steg för steg:
            * 1. Klicka "+ Set deadline".
            * 2. Använd indatan för att fylla i datum.
            * 3. Klicka "Add".
    * Testfall 2 - Sätt deadline på bucketlist/lifelist som redan har en satt deadline
        * Indata - Datum: 2017-07-07
        * Utdata - Flashmeddelande: "You have already set a deadline."
        * Steg för steg:
            * 1. Klistra in URL:en för set deadline från testfall 1.
            * 2. Om formuläret dyker upp -> Använd indatan för att fylla i datum.
            * 3. Klicka "Add".
    * Testfall 3 - Sätt deadline med felaktigt format
        * Indata - Datum: 2017-06-hej
        * Utdata - Fältmeddelande: "Använd det efterfrågade formatet."
        * Steg för steg:
            * 1. Klicka "+ Set deadline".
            * 2. Använd indatan för att fylla i datum.
            * 3. Klicka "Add".
* Test suit **F9** – Checka av mål på bucketlist/lifelist
    * Testfall 1 - Checka av ocheckat mål
        * Indata - Klick i checkbox.
        * Utdata - Målet blir checkat och progress baren går upp.
        * Steg för steg:
            * 1. Klicka på checkboxen vid ett mål.
    * Testfall 2 - Checka av redan checkat mål
        * Indata - Klick i checkbox som redan är checkad.
        * Utdata - Målet blir avcheckat och progress bar går ner.
        * Steg för steg:
            * 1. Klicka på checkboxen vid ett redan checkat mål.
* Test suit **F10** – Publicera bild vid checkat mål på bucketlist/lifelist
    * Testfall 1 - Publicera bild med korrekta uppgifter
        * Indata - Klick "Lägg till bild", klick "Bläddra", välj fil i rätt format och storlek, välj "Lägg till", klick "Ladda upp".
        * Utdata - Bilden publiceras vid det avklarade målet.
        * Steg för steg:
            * 1. Klicka på "Lägg till bild".
            * 2. Klicka på "Bläddra".
            * 3. Välj fil i .jpg eller .png format och inte större än 5 mb.
            * 4. Klicka på "Lägg till".
            * 5. Klicka på "Ladda upp".
    * Testfall 2 - Publicera bild med felaktiga uppgifter
        * Indata - Klick "Lägg till bild", klick "Bläddra", välj fil med fel format, välj "Lägg till", klick "Ladda upp".
        * Utdata - Error. Felmeddelande: Filen måste vara av typen .jpg eller .png.
        * Steg för steg:
            * 1. Klicka på "Lägg till bild".
            * 2. Klicka på "Bläddra".
            * 3. Välj fil i .txt format.
            * 4. Klicka på "Lägg till".
            * 5. Klicka på "Ladda upp".
* Test suit **F11** – Publicera text vid checkat mål på bucketlist/lifelist
    * Testfall 1 - Publicera text med korrekta uppgifter
        * Indata - Klick "Lägg till text", klick i textfältet, skriv: "Målet avklarat 7 juni 2017", klick "Klar".
        * Utdata - Texten publiceras vid det avklarade målet.
        * Steg för steg:
            * 1. Klicka på "Lägg till text".
            * 2. Klicka i textfältet.
            * 3. Skriv: Målet avklarat 7 juni 2017.
            * 4. Klicka på "Klar".
    * Testfall 2 - Publicera text med felaktiga uppgifter
        * Indata - Klick "Lägg till text", klick i textfältet, klick "Klar".
        * Utdata - Error. Felmeddelande: Textfältet får inte vara tomt.
        * Steg för steg:
            * 1. Klicka på "Lägg till text".
            * 2. Klicka i textfältet.
            * 3. Klicka på "Klar".
* Test suit **F12** – Chatta
    * Testfall 1 - Skicka meddelande med innehåll
        * Indata - Klick "Chat", klick i textfältet, skriv: "Hej", enter.
        * Utdata - Meddelandet publiceras i chatten.
        * Steg för steg:
            * 1. I menyn klicka på "Chat".
            * 2. Klicka i textfältet.
            * 3. Skriv: Hej.
            * 4. Klicka enter.
    * Testfall 2 - Ta emot meddelande med innehåll
        * Indata - Klick "Chat", klick "Chat", klick i textfältet, skriv: "Hej", enter.
        * Utdata - Meddelandet publiceras i båda chattfönstren.
        * Steg för steg:
            * 1. I menyn klicka på "Chat".
            * 2. I menyn klicka på "Chat" igen.
            * 3. I första chattfönstret - Klicka i textfältet.
            * 4. I första chattfönstret - Skriv: Hej.
            * 5. Klicka enter.
* Test suit **F13** – Låsa en bucketlist/lifelist
    * Testfall 1 - Lås en bucketlist/lifelist
        * Indata - Klick "Min sida", klick på ett grönt hänglås.
        * Utdata - Bucketlist/lifelist får ett rött hänglås och listan kan inte ändras annat än att checka av mål.
        * Steg för steg:
            * 1. I menyn klicka på "Min sida".
            * 2. Klicka på ett grönt hänglås i övre högra hörnet på en lista.
    * Testfall 2 - Lås upp en bucketlist/lifelist
        * Indata - Klick "Min sida", klick på ett rött hänglås.
        * Utdata - Bucketlist/lifelist får ett grönt hänglås och listan går att ändra på.
        * Steg för steg:
            * 1. I menyn klicka på "Min sida".
            * 2. Klicka på ett rött hänglås i övre högra hörnet på en lista.