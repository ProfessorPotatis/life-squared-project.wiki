### Analys av föregående iteration
Implementation av F4, F5, F6 och F7 blev klart i veckan. Jag har gjort om headern för applikationen för att göra den mer responsiv och lagom stor. Jag har även ändrat styling på applikationen i ett försök att göra den mer attraktiv och användarvänlig. Det innebär bland annat att jag har dragit ner på antal klick en användare behöver göra för att kunna logga in, inloggningen erbjuds nu redan på förstasidan.

I mina vyer har jag lagt till en unAuthenticated-meny och en authenticated-meny. Detta för att undvika att en icke inloggad användare ska klicka på sådant som bara ska vara tillgängligt för inloggade användare och för att inloggade användare inte ska behöva se menyval som "registrera" och "logga in". Detta höjer användarvänligheten och minskar antalet felmeddelanden.

En sak som inte har fungerat särskilt bra denna veckan är testningen av F3. Problemet är att jag måste vara inloggad för att kunna testa att utloggningen fungerar som den ska. Mycket tid har gått åt att försöka hitta en lösning där jag först kan logga in och sedan direkt logga ut för att se att resultatet av utloggningen stämmer överens med redirect till startsidan. Jag hoppas kunna lösa det hela med supertest och superagent i den kommande iterationen.
 
Annars har tidsskattningen fungerat bra denna veckan, jag har legat nära den skattade tiden på samtliga punkter. Det känns som att man börjar komma in i hur lång tid saker och ting tar att göra och därför är bättre på att uppskatta tiden.

#### Tidsrapport iteration 3
|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|----------:|----------:|
|Handledarmöte |Leverans och presentation av föregående sprint|Klart|1|0.5|
|Header |Gör headern mindre i Photoshop och implementera i appen|Klart|2|1.5|
|Testning – F3 |Slutför testning av F3|Påbörjad|4|3.5|
|Implementation – F4 |Fortsätt implementationen av F4, koppla till inloggad användare|Klart|5|3|
|Implementation – F5 F6 F7 |Koppla bucketlist/lifelist till inloggad användare, lägg till mål till specifik bucketlist/lifelist|Klart|8|7.5|
|Övrig dokumentation |Kontinuerligt arbete med krav, risker och eventuella testrapporter|Påbörjad|1|0.5|	
|Sprint backlog |Skapa för iteration 4|Klart|1|0.75|
| | |Summa|20|17.25|
| | |Tid sedan föregående iteration| |64.75|
| | |Tid totalt i projektet| |82|

#### Mål för iterationen 4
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