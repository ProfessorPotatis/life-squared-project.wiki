### Analys av föregående iteration
Testning av F3 blev klart denna veckan efter att supertest och superagent krånglade för mig i föregående iteration. Nu har jag lärt mig hur jag ska testa de funktioner som ligger gömda bakom en inloggning. Jag var dock tvungen att kommentera bort csrfProtection under testning för att få det att fungera.

Jag har även brutit ut kod ur router.js, så att filen blir lättare att följa och testning blir lättare att genomföra på enhetsnivå av de olika funktionerna.

Testning av F5 och F6 påbörjades och blev klart, dock hann jag inte med testning av F8 då min planering var bristfällig. Jag hade glömt av att majoriteten av veckan skulle spenderas i Norge med min familj, men känner ändå att jag hann med det mesta av det jag satt upp att jag skulle göra under veckan. Testning av F8 flyttas fram till nästa iteration.

Denna veckan är samtliga funktionella krav med hög prioritet implementerade, med undantag för att det vid avcheckning av mål inte händer något med användarens progress bar. Det kommer att åtgärdas i iteration 5. I iteration 5 påbörjas implementering av de funktionella krav som har medel prioritet.

#### Tidsrapport iteration 4
|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|----------:|----------:|
|Handledarmöte |Leverans och presentation av föregående sprint|Klart|1|0.75|
|Testning – F3 |Slutför testning av F3|Klart|4|2|
|Källkod |Bryt ut återkommande kod ur router.js och placera i moduler som går att återanvända|Klart|2|2|
|Testning – F5 F6 F8 |Utforma automatiserade tester för F5 F6 F8|Påbörjad|6|2|
|Implementation – F8 F9 |Möjliggör deadline och avcheckning av mål|Påbörjad|5|3|
|Övrig dokumentation |Kontinuerligt arbete med krav, risker och eventuella testrapporter|Påbörjad|1|0.25|	
|Sprint backlog |Skapa för iteration 5|Klart|1|0.5|
| | |Summa|20|10.5|
| | |Tid sedan föregående iteration| |82|
| | |Tid totalt i projektet| |92.5|

#### Mål för iterationen 5
|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|----------:|----------:|
|Handledarmöte |Leverans och presentation av föregående sprint|Klart|1|0.5|
|Testning – F7, F8, F9 |Utför de manuella testerna och skriv testrapport|Klart|3|3.5|
|Implementation – F9 |Koppla progress bar till avcheckade mål|Klart|3|2.5|
|Implementation – F9 |Spara checkbox "checked"-värden till databasen, så att de fortfarande är checkade vid nästa inloggning|Klart|3|6|
|Implementation – F10 F11 |Möjliggör publicering av bild och text vid avcheckat mål|Ej påbörjat|6| |
|Implementation – F12 |Möjliggör chattfunktion för inloggade användare|Klart|5|4.5|
|Implementation – F12 |Lägg till en lista över inloggade chatt-användare|Ej påbörjat|2| |
|Övrig dokumentation |Kontinuerligt arbete med krav, risker och eventuella testrapporter|Påbörjad|1|0.5|	
|Sprint backlog |Skapa för iteration 6|Klart|1|1|
| | |Summa|25|18.5|
| | |Tid sedan föregående iteration| |92.5|
| | |Tid totalt i projektet| |111|