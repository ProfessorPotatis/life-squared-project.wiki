I nedanstående tabell återfinns projektets identifierade risker i prioritetsordning. Prioriteringen utgår från hur hög sannolikheten är att risken inträffar och hur stora konsekvenserna det blir till följd av det. Sannolikhet och konsekvens sätts på en skala från 1 till 5, där 1 är låg sannolikhet och små konsekvenser och 5 är hög sannolikhet och stora konsekvenser. En risk där sannolikheten för att det inträffar är 4 och där konsekvenserna är en 5 får en prioritet på 20 (sannolikhet multiplicerat med konsekvens).  

|Risknamn|Beskrivning|Sannolikhet|Konsekvens|Prioritet|
|--------|-----------|-----------|----------|---------|
|Teknik |T1. Utvecklade komponenter fungerar inte ihop i integreringen|4|5|20|
|Teknik |T2. Säkerheten är dåligt implementerad och läcker information|4|5|20|
|Schema |S1. För optimistisk tidsplanering vad gäller implementationen|5|4|20|
|Teknik |T3. Produkten är för komplex att implementera|3|5|15|
|Krav |K1. Kraven på produkten förändras ofta|3|4|12|
|Personal |P1. Bristande kunskap i teknikerna som används|3|4|12|
|Personal |P2. Övriga kurser tar tid från projektet|3|4|12|
|Teknik |T4. Utvecklingsmiljö går sönder (dator - inget att jobba på, ingen tillgång till källkod)|2|5|10|
|Teknik |T5. Teknikerna fungerar inte ihop|2|4|8|
|Teknik |T6. "Over-engineered" produkt|2|3|6|
|Krav |K2. Kraven är oklara i sin utformning och öppna för tolkning|1|4|4|

## Riskbevakning
Här presenteras hur jag har tänkt att hålla koll på riskerna för att undvika att de inträffar.

|Risk|Markörer/Tecken|Bevakningsstrategi|
|----|---------------|------------------|
|T1 |Utvecklade komponenter fungerar inte ihop i testerna|Testa tidigt och ofta (Unit och Integration)|
|T2 |Tester visar på läckande information|Testa för potentiella attacker|
|S1 |Övertid på identifierade uppgifter|Skriv tidsrapport|
|T3 |Tar längre tid än förväntat och källkoden är svårhanterlig|Skriv tidsrapport och håll koll på källkoden|
|K1 |Kraven ändras varje sprint|Håll koll på product backlog|
|P1 |Uppgifterna tar längre tid än förväntat|Skriv tidsrapport|
|P2 |Övertid på andra kursers uppgifter|Skriv tidsrapport|
|T4 |Utvecklingsmiljön fungerar inte|?|
|T5 |Tester visar på fail|Testa tidigt och ofta|
|T6 |Onödiga features, komplicerad produkt, produkten håller sig inte till kraven|Hålla koll på product backlog|
|K2 |Kraven kan tolkas på mer än ett sätt|Hålla koll på product backlog|

## Riskhantering
Här presenteras hur jag har tänkt minska sannolikheten för att riskerna inträffar och hur konsekvenserna kan mildras.

|Risk|Sannolikhetshantering|Konsekvenshantering|
|----|---------------------|-------------------|
|T1 |Testa komponenterna var för sig innan integrering|Lägg tid på att testa komponenterna|
|T2 |Läs på om säkerhet och implementera den från start|Hantera inte känsliga uppgifter som är onödiga för applikationen|
|S1 |Lägg till "slack-time" i tidsplaneringen|Lägg några timmar per helg för att lösa det mest akuta. Prioritera uppgifterna.|
|T3 |Ha realistiska mål som går att uppnå och bygg på därifrån|Förenkla produkten|
|K1 |Ha väl utarbetade krav tidigt|Lägg tid på att ta fram kraven och att skriva dem så detaljerat som möjligt|
|P1 |Läs på om teknikerna som ska användas innan de används|Använd bara tekniker du har koll på eller har läst på om. Ha fallback tekniker.|
|P2 |Planera och öronmärk tid specifikt för projektet|Lägg några timmar per helg för att lösa det mest akuta. Prioritera uppgifterna.|
|T4 |Arbeta inte på din osäkra dator eller använd instabila utvecklingsverktyg|Backup all källkod, skriv all dokumentation direkt på GitHub wiki:n, låna annan dator|
|T5 |Läs på om teknikerna som ska användas innan de används|Använd bara tekniker som du har koll på att de fungerar ihop. Ha fallback tekniker.|
|T6 |Håll dig till planeringen och sväva inte ut, fokusera|Prioritera dina features/krav och beta av dem pö om pö|
|K2 |Ha tydliga krav som inte är öppna för tolkning|Lägg tidigt ner tid på att skriva tydliga krav|