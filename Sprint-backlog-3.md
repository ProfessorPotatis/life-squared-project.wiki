### Analys av föregående iteration
Att utforma tester för F1, F2 och F3 har tagit mycket längre tid än planerat. Främst på grund av konfigureringen av min mongoose databas, som gjorde det omöjligt att stänga en mongoose connection inuti mina test suits. Det tog lång tid att felsöka, då jag lyckades få felmeddelanden som handlade om helt andra saker än mongoose. När jag väl skrivit om min konfiguration för mongoose så började det fungera som det var tänkt. Själva testramverket har fungerat bra och jag försöker i alla tester komma på fler än en sak att testa för, exempelvis inte bara att det gick bra att spara ner en registrerad användare i databasen, utan också att den verkligen är en instans av RegisterUser och innehåller rätt properties.

När testningen drog i väg och alla felmeddelanden blev för mycket för mig hann jag påbörja implementationen av F4, en personlig sida för den inloggade användaren. I nuläget är den personliga sidan densamma för samtliga användare, eftersom att jag inte hunnit koppla en personlig sida till den enskilda användaren ännu. Samma sak gäller för bucketlists och lifelists som skapas, de är inte heller kopplade till den användaren som skapade dem, men det kommer att åtgärdas under kommande vecka.

Jag känner också att jag måste börja bryta ut kod från router.js och skapa metoder där det går, eftersom att filen börjar bli lite lång och svår att överskåda. Det skulle även underlätta det fortsatta testandet, då det hittills har varit ganska svårt att testa bara en funktion eller metod i taget.

#### Tidsrapport iteration 2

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

#### Mål för iterationen 3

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