### Analys av föregående iteration
Jag har hunnit implementera kraven F1, F2 och F3 i min product backlog och påbörjat U1, U2, U3, R2, P1 och S1. Tagit fram en header i Photoshop. Bestämt namn för applikationen. Påbörjat jobbet med säkerheten, bland annat mot attacker som exempelvis XSS, csrf, data injection och clickjacking med hjälp av helmetjs, Node.js CSRF protection middleware och express-secure-handlebars. Satt applikationen i produktion med hjälp av DigitalOcean droplets one-click-apps Ubuntu MongoDB 3.2.7 on 14.04, vilket gör att man nu kan komma åt min applikation för eventuella tidiga användartester. Jag har med hjälp av kursen 1dv024s kursmaterial genererat self signed certificates, fått igång och använder mig av nginx som reverse proxy och pm2 som process manager. Det enda jag skjuter på till nästa vecka är att utforma test suits i testspecifikationen.

**Sammanfattat:** En produktiv vecka där man kan se utvecklingen gå framåt och där jag har kunnat sätta mig in i och använda mig av de tekniker som behövs för applikationen. Vilket i sin tur gör att jag minskat risken för att projektet skulle misslyckas helt och hållet.

#### Tidsrapport iteration 1

|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|----------:|----------:|
|Handledarmöte |Leverans och presentation av föregående sprint|Klart|1|0.5|
|Product backlog |Jobba vidare med kraven|Påbörjad|3|0.5|
|Implementation |Jobba undan identifierade risker|Påbörjad|8|12|
|Testplan |Börja utforma testplan|Påbörjad|4|4|
|Övrig dokumentation |Kontinuerligt arbete|Ej påbörjat|3|–|	
|Sprint backlog |Skapa för iteration 2|Klart|1|0.75|
| | |Summa|20|17.75|
| | |Tid sedan föregående iteration| |26|
| | |Tid totalt i projektet| |43.75|

#### Mål för iterationen 2

|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|----------:|----------:|
|Handledarmöte |Leverans och presentation av föregående sprint|Klart|1|0.75|
|Testplan |Fyll på med test suits|Klart|4|2.25|
|Testning – F1 F2 F3 |Börja utforma automatiserade enhetstest för redan implementerade funktioner|Påbörjad|4|13|
|Implementation – F4 |Beta av kraven i product backlog|Påbörjad|8|4|
|Övrig dokumentation |Kontinuerligt arbete med krav, risker och eventuella testrapporter|Påbörjad|2|0.5|	
|Sprint backlog |Skapa för iteration 3|Klart|1|0.5|
| | |Summa|20|21|
| | |Tid sedan föregående iteration| |43.75|
| | |Tid totalt i projektet| |64.75|