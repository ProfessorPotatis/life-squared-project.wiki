### Analys av föregående iteration
De manuella testerna och skrivandet av rapporten för kraven F7, F8 och F9 tog en halvtimma längre än förväntat. Jag testade min applikation själv på tre olika enheter (Macbook Pro, PC Taurus och iPhone 5s) med webbläsare av olika versioner och lät sedan min sambo köra igenom testfallen på sin Android Nexus 5X, för att kunna se hur någon som inte suttit med applikationen innan beter sig i den och hur han tolkade testfallen. Att testa på så många olika enheter och i olika webbläsare av olika versioner var bra för att kunna identifiera fel som måste åtgärdas för att applikationen ska fungera på fler än en enhet.

När det kommer till implementation så har jag hunnit implementera F9 och F12 och även lagt till två punkter i målen för iterationen. (Nya: Punkt 4 och 7 i tidsrapporten för iteration 5 här nedanför). Jag blev dock bara klar med den ena av de nya punkterna och flyttar därför fram den andra till nästa iteration.

I implementationen av F9 hade jag problem med att få de checkade checkboxarna att sparas ner i databasen, för att de skulle fortsätta vara checkade vid kommande inloggningar, vilket gjorde att det tog två timmar längre tid än jag hade planerat. Jag löste det till slut med EventEmitter och min socket.io där klienten emittar ett event till servern som i sin tur anropar databasen och söker fram det checkade målet och ändra det boolska värdet från false till true och sparar.

F10 och F11: Jag kikade lite snabbt på hur publicering av bild och text vid checkat mål kunde implementeras, men valde istället att implementera F12, chattfunktionen, först då det är något jag har suttit med tidigare. Även i chattfunktionen använder jag mig av EventEmitter och socket.io för att kommunicera mellan klient och server. Det jag personligen tycker saknas i chattfunktionen är en lista på inloggade användare, vilket jag har tänkt implementera i kommande iteration, då det i nuläget bara skrivs ut ett meddelande om att en ny användare connectat till chatten och inte vilka som redan är inne.

Iterationen har i övrigt gått bra, bortsett från att jag inte hunnit med implementering av publicering av bild och text, kraven F10 och F11. De flyttas därför fram till kommande iteration.

#### Tidsrapport iteration 5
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

#### Mål för iterationen 6
|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|----------:|----------:|
|Handledarmöte |Leverans och presentation av föregående sprint|Klart|1|0.5|
|Förbättringspunkter |Arbeta med förbättringspunkterna från testrapporten|Klart|6|7|
|Implementation – F10 F11 |Möjliggör publicering av bild och text vid avcheckat mål|Klart|6|5|
|Implementation – F12 |Lägg till en lista över inloggade chatt-användare|Påbörjad|2|3.5|
|Testning – F7, F8, F9, F10, F11, F12 |Utför de manuella testerna och skriv testrapport|Klart|4|3|
|Implementation – F13 |Möjliggör låsning av bucketlist och lifelist|Ej påbörjat|2| |
|Implementation – F14 |Lägg till inspirationssida som man kan lägga till mål från på sina egna bucketlist och lifelist|Ej påbörjat|5| |
|Övrig dokumentation |Kontinuerligt arbete med krav, risker och eventuella testrapporter|Ej påbörjat|1| |	
|Sprint backlog |Skapa för iteration 7|Klart|1|1|
| | |Summa|28|20|
| | |Tid sedan föregående iteration| |111|
| | |Tid totalt i projektet| |131|