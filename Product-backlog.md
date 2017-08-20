Kraven i project backlog har blivit uppdelade utifrån FURPS+ modellens kategorier. För de krav där det är tillämpligt används user stories för att beskriva kravet och i övriga fall används "Systemet skall...". Kraven i varje kategori är prioriterade baserat på värde för produkten.

I sprint backlogs kommer de enskilda kraven att refereras till med det ID de fått i project backlog.  
**Exempel: F1 refererar till det första kravet i Functionality kategorin.**

## Functionality
|ID|Namn|Beskrivning/User story|Beroenden|Status|Prioritet|
|--|----|----------------------|---------|------|---------|
|F1 |Registrera användare|Som användare vill jag kunna skapa ett konto för att kunna logga in|–|Klart|Hög|
|F2 |Logga in användare|Som användare vill jag kunna logga in för att använda applikationen|F1|Klart|Hög|
|F3 |Logga ut användare|Som användare vill jag kunna logga ut från applikationen för att undvika att någon annan kan använda applikationen i mitt namn|F2|Klart|Hög|
|F4 |Personlig sida|Som användare vill jag ha en personlig sida för att ha koll på alla mina bucketlists/lifelist och för att se min progress|F2|Klart|Hög|
|F5 |Skapa bucketlists|Som användare vill jag kunna skapa en eller flera bucketlists för att samla mina mål|F4|Klart|Hög|
|F6 |Skapa lifelist|Som användare vill jag kunna skapa en enda lifelist för att samla mina mål|F4|Klart|Hög|
|F7 |Lägga till mål|Som användare vill jag kunna lägga till mål på mina bucketlists/lifelist för att hålla koll på och samla mina mål i livet på ett och samma ställe|F5, F6|Klart|Hög|
|F8 |Sätta deadline|Som användare vill jag kunna sätta en deadline på mina bucketlists/lifelist för att uppnå mina mål inom en viss tid|F7|Klart|Hög|
|F9 |Checka av mål|Som användare vill jag kunna checka av de mål som jag har uppnått för att få koll på vilka mål som är uppfyllda|F7|Klart|Hög|
|F10 |Publicera bild|Som användare vill jag kunna publicera en bild för att visa att jag har uppfyllt ett mål på min bucketlist/lifelist|F9|Klart|Medel|
|F11 |Publicera text|Som användare vill jag kunna publicera en text för att beskriva upplevelsen från att jag uppfyllde ett mål på min bucketlist/lifelist|F9|Klart|Medel|
|F12 |Chatta|Som användare vill jag kunna chatta med andra användare för att få kontakt med likasinnade, kunna ställa frågor och få tips|F2|Klart|Medel|
|F13 |Låsa bucketlist/lifelist|Som användare vill jag kunna låsa mina bucketlists/lifelist för att undvika att ta bort mål som jag faktiskt vill uppnå|F7|Klart|Medel|
|F14 |Inspiration|Som användare vill jag kunna få inspiration om mål att lägga till på min bucketlist/lifelist för att få tips på mål jag annars inte hade hittat på själv|F2|Klart|Låg|

## Usability
|ID|Namn|Beskrivning/User story|Beroenden|Status|Prioritet|
|--|----|----------------------|---------|------|---------|
|U1 |UI|Som användare vill jag att user interface ska vara lätt att förstå för att jag ska slippa lägga massa tid på att lära mig hur applikationen fungerar|–|Klart|Hög|
|U2 |Responsiv|Som användare vill jag kunna använda applikationen på mobila enheter för att inte vara beroende av dator|–|Klart|Hög|
|U3 |WCAG 2.0|Systemet skall uppfylla kraven för WCAG 2.0 level A|–|Klart|Medel|


## Reliability
|ID|Namn|Beskrivning/User story|Beroenden|Status|Prioritet|
|--|----|----------------------|---------|------|---------|
|R1 |Felhantering|Som användare vill jag att errors ska hanteras för att undvika att applikationen kraschar för att jag ska få en bra användarupplevelse|–|Klart|Hög|
|R2 |Felhantering användarinput|Som användare vill jag få beskrivande felmeddelanden när jag gör något fel för att kunna rätta till felen|–|Klart|Hög|

## Performance
|ID|Namn|Beskrivning/User story|Beroenden|Status|Prioritet|
|--|----|----------------------|---------|------|---------|
|P1 |Skalbart användare|Systemet skall ha en skalbar backend för att kunna hantera ett växande antal användare|–|Klart|Hög|

## Supportability
|ID|Namn|Beskrivning/User story|Beroenden|Status|Prioritet|
|--|----|----------------------|---------|------|---------|
|S1 |Bugs och issues|Systemet skall ha sin källkod tillgänglig på GitHub för att bugs och issues ska kunna kartläggas|-|Klart|Hög|