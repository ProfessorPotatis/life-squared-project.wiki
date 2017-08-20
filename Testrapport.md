Här redovisas resultatet av de manuella och automatiserade testerna. De manuella testerna finns närmare beskrivna i [testspecifikationen](Testspecifikation) under rubriken "Manuell testning". De automatiserade testerna finns beskrivna i [testspecifikationen](Testspecifikation) under rubriken "Automatiserad testning" och dokumenteras med [testkoden](https://github.com/ProfessorPotatis/life-squared-project/tree/master/test).

## Manuell testning
### 5 maj, klockan 14.40
**Version:** 0.1  
**Beskrivning av testmiljö**  
MacBook Pro, OS X El Capitan version 10.11.6.  
Webbläsare:
* Firefox 52.0.1
* Chrome 58.0.3029.96
* Safari 10.1

Taurus PC, Windows 10.  
Webbläsare:
* Microsoft Edge 14.14393
* Firefox 53.0

iPhone 5s, iOS 10.2.1.  
Webbläsare:
* Safari 602.1

Nexus 5X, Android 7.1.2 Nougat.  
Webbläsare:
* Chrome 58.0.3029.83

|Krav|Testfall|Status|Kommentar|
|----|--------|------|---------|
|F7 |1|Pass|Fungerar i samtliga testmiljöer.|
|F7 |2|Pass & Fail|Fungerar i MacBook Pro, PC Edge och Nexus 5X. I iPhone 5s dyker inget felmeddelande upp, utan ett tomt mål läggs till i listan. I PC FireFox dyker inget felmeddelande upp, utan fältet blir bara rött. Inget mål läggs dock till i listan, vilket är bra.|
|F7 |3|Fail|Inspirationssidan är inte implementerad än.|
|F8 |1|Fail|På MacBook Pro, iPhone 5s, PC och Nexus 5X läggs deadline till, men den använder sig av fel tidszon. Nexus 5X -5 timmar, resterande -4 timmar.|
|F8 |2|Pass|Fungerar i samtliga testmiljöer. Formuläret för att skriva in deadline dyker inte upp alls (BRA!), utan felmeddelandet skrivs ut direkt.|
|F8 |3|Pass & Fail|Fungerar i MacBook Pro, PC Edge och Nexus 5X. I iPhone 5s dyker inget felmeddelande upp, utan man redirectas till userpage. Det felaktiga formatet läggs dock inte till som deadline, vilket är bra. På PC Firefox dyker inget felmeddelande upp, utan fältet blir bara rött.|
|F9 |1|Fail|Fungerar i samtliga testmiljöer, målet blir checkat. Checkbox är dock inte kopplad till progress bar än, vilket ger fail.|
|F9 |2|Fail|Fungerar i samtliga testmiljöer, målet blir avcheckat. Checkbox är dock inte kopplad till progress bar än, vilket ger fail.|

**Förbättringspunkter**  
1. **LÖST!** I Nexus 5X ser layouten komprimerad ut. Bakgrundsbilden fyller inte hela skärmen och alla element samsas på övre halvan av browserfönstret.  
**Lösning:** Android stödjer inte CSS background-size: cover eller 100% 100%. När jag ändrade till background-size: auto auto, så ser layouten ut som den ska även på Android.

2. **LÖST!** Åtgärda felmeddelanden för iPhone 5s och PC Firefox när mål-formuläret saknar innehåll.  
**Lösning:** Safari iOS har inte haft stöd för formulärs felmeddelanden i tidigare versioner av webbläsaren. I och med uppdateringen av Safari iOS 10.3 som släpptes 27 mars 2017 finns nu stöd för detta, men en JavaScript lösning vore på sin plats för att undvika att användare av tidigare versioner av iOS lägger till tomma mål och icke-namngivna bucketlists och lifelists. I Firefox version 53.0 som användes som webbläsare i test på PC berodde problemet på en bug i just den versionen av webbläsaren. Läs mer om den här: [Bugzilla rapporten](https://bugzilla.mozilla.org/show_bug.cgi?id=1358487). Problemet i Firefox 53.0 är nu åtgärdat.

3. **LÖST!** Åtgärda och undvik att iPhone 5s lägger till tomma mål i listorna. Visa felmeddelande!  
**Lösning:** Löstes i samband med implementation av JavaScript lösningen från punkt 2.

4. **LÖST!** Implementera inspirationssidan för att kunna köra F7 testfall 3.

5. **LÖST!** Åtgärda tidszonen som deadline sparas i. Kolla inbyggda funktioner som Date tillhandahåller?  
**Lösning:** Ändrade tidszon på servern med hjälp av "sudo dpkg-reconfigure tzdata", då det visade sig att servern utgick från annan tidszon än Europe/Stockholm.

6. **LÖST!** Åtgärda att iPhone 5s redirect till userpage när deadline-datumet inte använder sig av rätt format. Visa felmeddelande!  
**Lösning:** Löstes i samband med implementation av JavaScript lösningen från punkt 2.

7. **LÖST!** Åtgärda så att PC Firefox visar felmeddelande när deadline-datum inte använder rätt format.  
**Lösning:** Löstes i samband med att Firefox åtgärdade buggen i version 53 av webbläsaren. Läs mer om den här: [Bugzilla rapporten](https://bugzilla.mozilla.org/show_bug.cgi?id=1358487).

8. **LÖST!** Implementera progress bar kopplad till checkboxes.  
**Lösning:** Implementerades i iteration 5, men fungerade inte i Safari browser. Lade till window.onload i klient script och nu fungerar det i samtliga testade browsers.

**Analys**  
När jag går in på applikationen på MacBook Pro i webbläsaren Safari fungerar först inte designen. Meny och inloggningsformulär dyker upp, men headern har fel storlek och bakgrundsbilden är helvit istället för en mörk tegelvägg. Efter att ha uppdaterat sidan tre gånger läses CSS äntligen in. Problemet kan bero på cachen.

Systemet känns stabilt i:
* MacBook Pro Firefox, Chrome och Safari.
* PC Edge.

Systemet känns skakigt i:
* iPhone 5s.
* Nexus 5X.
* PC Firefox.

Det som gör att systemet känns skakigt i ovanstående testmiljöer framgår av förbättringspunkterna.

---

## Manuell testning
### 14 maj, klockan 12:50
**Version:** 0.2  
**Beskrivning av testmiljö**  
MacBook Pro, OS X El Capitan version 10.11.6.  
Webbläsare:
* Firefox 52.0.1
* Chrome 58.0.3029.96
* Safari 10.1

Taurus PC, Windows 10.  
Webbläsare:
* Microsoft Edge 14.14393
* Firefox 53.0

iPhone 5s, iOS 10.3.1. **UPPDATERAD!**  
Webbläsare:
* Safari 602.1

Nexus 5X, Android 7.1.2 Nougat.  
Webbläsare:
* Chrome 58.0.3029.83

|Krav|Testfall|Status|Kommentar|
|----|--------|------|---------|
|F7 |1|Pass|Fungerar i samtliga testmiljöer.|
|F7 |2|Pass|Fungerar i samtliga testmiljöer.|
|F7 |3|Fail|Inspirationssidan inte implementerad än.|
|F8 |1|Pass|Fungerar i samtliga testmiljöer.|
|F8 |2|Pass & Fail|I samtliga testmiljöer visas felmeddelandet som det ska, men progress baren är inte längre ifylld trots att den ska vara det. showProgress funktionen verkar inte köras efter att felmeddelandet visas.|
|F8 |3|Pass|Fungerar i samtliga testmiljöer.|
|F9 |1|Pass|Fungerar i samtliga testmiljöer.|
|F9 |2|Pass|Fungerar i samtliga testmiljöer.|
|F10 |1|Pass|Fungerar i samtliga testmiljöer, men knappen för uppladdning syns inte förrän man har uppdaterat sidan efter att ha checkat av ett mål.|
|F10 |2|Pass & Fail|Fungerar i samtliga testmiljöer, förutom PC Edge där det gick att ladda upp en fil som inte är en bild. I övriga testmiljöer är det inte ens möjligt att välja en annan fil än en bildfil.|
|F11 |1|Pass|Fungerar i samtliga testmiljöer.|
|F11 |2|Fail|Fungerar inte i någon av testmiljöerna. Laddar upp tomt textfält, vilket inte ska vara möjligt.|
|F12 |1|Pass & Fail|Fungerar i samtliga testmiljöer, förutom PC Edge.|
|F12 |2|Pass & Fail|Fungerar i samtliga testmiljöer, förutom PC Edge.|

**Förbättringspunkter**  
1. **LÖST!** Knappen för uppladdning av bild och text syns inte förrän man har uppdaterat sidan efter att ha checkat i ett mål. Gäller i samtliga testmiljöer.  
**Lösning:** Satte ett attribut som förändrar knappens synlighet i DOMen beroende på om målet är checkat eller inte.
2. **LÖST!** I uppladdning av text och bild ska det inte vara möjligt att ladda upp ett tomt textfält. Lägg till required på textfältet.  
**Lösning:** La till required på textfältet.
3. **LÖST!** På PC Edge är det möjligt att ladda upp annan fil än en bildfil i uppladdning av text och bild. Ska inte vara möjligt!  
**Lösning:** La till serverside validering av vad det är för slags fil som laddas upp. Är det annan fil än bild skrivs ett valideringsmeddelande ut och användaren får försöka igen.
3. **LÖST!** Bilder i MacBook Safari är i full storlek och skalas inte ner som det är tänkt.  
**Lösning:** Löstes i samband med CSS för olika devices och screensizes.
4. **LÖST!** När man i samtliga testmiljöer försöker sätta en redan satt deadline så visas felmeddelandet som det ska, men progress baren är inte längre ifylld trots att den ska vara det.  
**Lösning:** Problemet var en if-sats i klient-scriptet. Jag la till setDeadline som ok path för att scriptet skulle köras även när felmeddelandet skrivits ut.
5. **LÖST!** I iPhone 5s och Nexus 5X ser layouten inte ut som den ska på userpage. Headern har vit bakgrund och bakgrundsbilden täcker inte hela browserfönstret.  
**Lösning:** Löstes med overflow och height i CSS html och body.
6. **LÖST!** På PC Firefox och Edge ser layouten inte ut som den ska. Bakgrundsbilden fyller inte hela fönstret. Kan bero på att background-size förändrats sedan sist och inte längre är satt till cover, utan till auto auto.  
**Lösning:** Skapade CSS för olika devices och screensizes.
7. **KOMMER INTE LÖSA!** Chatten fungerar inte alls i PC Edge. Ingen connection, går inte att skicka meddelanden, meddelanden om nya användare som connectat uteblir osv.  
**Anledning:** Edge och IE stödjer inte användandet av templates som används i min chatt, därför har jag implementerat en alert som berättar att chatten inte är supported i Microsoft Edge och Internet Explorer. Microsoft jobbar på att stöjda templates, men tills dess måste användarna använda sig av en annan webbläsare än Edge och IE.

**Analys**  
Man kan se utveckling från föregående körning av de manuella testerna, mycket av det som tidigare hade status Fail har nu fått status Pass. Systemet känns stabilt förutom att det är en del layout-problem, vilka framgår av förbättringspunkterna. Det behövs läggas ner tid på att få layouten rätt i samtliga testmiljöer. PC Edge är den enda testmiljö där systemet känns skakigt i nuläget, främst på grund av att chatten inte fungerar som den ska.

Systemet känns stabilt i:
* MacBook Pro Firefox, Chrome och Safari.
* iPhone 5s.
* Nexus 5X.
* PC Firefox.

Systemet känns skakigt i:
* PC Edge.

Det som gör att systemet känns skakigt i PC Edge framgår av förbättringspunkt nummer 7.

---

## Manuell testning
### 24 maj, klockan 12:56
**Version:** 0.3  
**Beskrivning av testmiljö**  
MacBook Pro, OS X El Capitan version 10.11.6.  
Webbläsare:
* Firefox 53.0.0 **UPPDATERAD!**
* Chrome 58.0.3029.96
* Safari 10.1

Taurus PC, Windows 10.  
Webbläsare:
* Microsoft Edge 15.15063 **UPPDATERAD!**
* Firefox 53.0

iPhone 5s, iOS 10.3.1.  
Webbläsare:
* Safari 602.1

Nexus 5X, Android 7.1.2 Nougat.  
Webbläsare:
* Chrome 58.0.3029.83

|Krav|Testfall|Status|Kommentar|
|----|--------|------|---------|
|F7 |3|Pass & Fail|Fungerar i samtliga testmiljöer. Förutom: MacBook Safari (problem med let i version 10, testa med var), iPhone 5s fungerar inte att lägga till.|
|F8 |2|Pass|Fungerar i samtliga testmiljöer.|
|F10 |2|Pass|Fungerar i samtliga testmiljöer.|
|F11 |2|Pass|Fungerar i samtliga testmiljöer.|
|F13 |1|Pass|Fungerar i samtliga testmiljöer.|
|F13 |2|Pass|Fungerar i samtliga testmiljöer.|

**Förbättringspunkter**  
1. **LÖST!** Implementera så att touch-event i iPhone 5s räknas som klick på inspirationssidan.
2. **LÖST!** Implementera var istället för let på selectList variabeln på inspirationssidan.

**Analys**  
Lite småfix kvar för att samtliga manuella tester ska ha status pass. Jag har valt att inte implementera stöd för chatten i Microsoft Edge, då den webbläsaren inte stödjer templates. Anledningen till detta beslutet grundar sig att det känns overkill att skriva om hela chatten bara för att den inte fungerar i en av webbläsarna. Den fungerar redan felfritt i övriga webbläsare. Det enda som fallerar i denna genomkörningen av de manuella testerna är att Safari kastar ett felmeddelande som gör att det inte går att lägga till mål från inspirationssidan på sin valda lista. Enligt Stackoverflow kan det bero på en bug i Safari version 10.1 och verkar kunna lösas genom att byta ut 'let' mot 'var' vid just den enskilda variabeln som krånglar. På iPhone 5s går det inte att lägga till mål från inspirationssidan, antagligen på grund av att det är ett klick-event som förväntas. Detta ska åtgärdas med hjälp av touch-event.

Systemet känns stabilt i:  
Samtliga testmiljöer.

---


## Automatiserad testning
De automatiserade testerna dokumenteras med hjälp av [testkoden](https://github.com/ProfessorPotatis/life-squared-project/tree/master/test). Nedanstående bilder visar hur test coverage har sett ut från när de första testerna kördes till då de sista automatiserade testerna kördes.

**OBS!** För att de automatiserade testerna ska fungera måste csrf kommenteras ut ur källkoden i router.js och respektive .hbs-fil.

### Test coverage 13 april, klockan 16.04
![Test coverage 13 april](https://github.com/ProfessorPotatis/life-squared-project/blob/master/_images/13-april-16.04.png?raw=true)

### Test coverage 17 april, klockan 16.23
![Test coverage 17 april](https://github.com/ProfessorPotatis/life-squared-project/blob/master/_images/17-april-16.23.png?raw=true)

### Test coverage 27 april, klockan 10.26
![Test coverage 27 april](https://github.com/ProfessorPotatis/life-squared-project/blob/master/_images/27-april-10.26.png?raw=true)

### Test coverage 5 maj, klockan 12.33
![Test coverage 5 maj](https://github.com/ProfessorPotatis/life-squared-project/blob/master/_images/5-maj-12.33.png?raw=true)