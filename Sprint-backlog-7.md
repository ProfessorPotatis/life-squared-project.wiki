### Analys av föregående iteration
Arbetet med förbättringspunkterna från testrapporten gick bra, men tog längre tid än vad jag först hade planerat. Det jag hade svårt med var bland annat att få layouten att fungera i Androidenheten, vars lösning i senare genomkörning av de manuella testerna visade sig krångla till layouten för större skärmar. Detta kommer att åtgärdas med hjälp av olika stylesheets gjorda utifrån skärmstorlek. Något annat som var svårt i arbetet med förbättringspunkterna var att få till rätt datum på produktionssidan för när en användare sätter en deadline. På produktionssidan användes en annan tidszon än vad som var tänkt, vilket var lätt åtgärdat men som ändå krånglade tills dess att jag fått alla bitarna på plats. Mycket research för en liten grej. I övrigt löstes förbättringspunkterna snabbt och enkelt.

Det går nu att publicera bild och text när ett mål är avcheckat, men jag har inte hunnit implementera att det bara ska gå att publicera EN bild och text per avcheckat mål. Det finns nu också en lista över inloggade chatt-användare, men där listan inte uppdateras på rätt sätt för en nyinloggad chatt-användare. En ny användare kan endast se sitt eget användarnamn på "Inloggad listan", tills dess att en annan användare skriver i chatten. När en annan användare skriver i chatten så läggs den användarens namn också till i "Inloggad listan".

Jag har hunnit köra igenom de manuella testerna igen på de fyra enheterna som användes i föregående testkörning. Kommentarer och analys till detta finns att hitta i [testrapporten](Testrapport), under 14 maj rubriken. Det största problemet nu är att chatten inte fungerar alls på PC med webbläsare Edge. Den fungerar dock felfritt på PC:n i Firefox. Sen är det mestadels layoutproblem som behövs åtgärdas.

Jag har flyttat fram implementation av F13 och F14 till iteration 7, då jag inte hann med det i iteration 6.

#### Tidsrapport iteration 6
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

#### Mål för iterationen 7
|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|----------:|----------:|
|Handledarmöte |Leverans och presentation av föregående sprint|Ej påbörjat|1|-|
|Implementation – F12 |Lägg till en lista över inloggade chatt-användare|Klart|2|2|
|Implementation – F13 |Möjliggör låsning av bucketlist och lifelist|Klart|2|1|
|Implementation – F14 |Lägg till inspirationssida som man kan lägga till mål från på sina egna bucketlist och lifelist|Klart|5|3|
|Förbättringspunkter – F10, F11, F12, F8, U2 |Arbeta med förbättringspunkterna från testrapporten|Klart|6|7.5|
|Navigering – U1 |Befinner man sig exempelvis i chatten så kan man inte gå direkt till att skapa en lista pga länkarna är trasiga i navigeringen|Klart|3|1.5|
|U3 |Kontrollera att systemet uppfyller kraven för WCAG 2.0 level A|Klart|2|2|
|Projektplan |Arbeta med projektplanen|Klart|3|2|
|Övrig dokumentation |Kontinuerligt arbete med krav, risker och eventuella testrapporter|Påbörjad|1|0.5|	
|Sprint backlog |Skapa för iteration 8|Klart|1|1|
| | |Summa|26|20.5|
| | |Tid sedan föregående iteration| |131|
| | |Tid totalt i projektet| |151.5|