##  Life²
Här återfinns dokumentationen för webbappen [Life²](https://207.154.220.135/).  
**OBS! Inte längre tillgänglig på grund av serverkostnader. Se [demonstrationsfilm](https://youtu.be/ToD0Cl8easE) istället.**  
Applikationen är tillgänglig via länken ovan och körs över HTTPS. Eftersom att jag använder mig av self signed certificates genereras det en varning som ni måste ta ställning till för att kunna fortsätta in på applikationen.

## Vision
[Projektvision](Projektvision)

## Product backlog
[Product backlog](Product-backlog)

## Iterationsplaner
* [Iteration 0](Sprint-backlog-0)
* [Iteration 1](Sprint-backlog-1)
* [Iteration 2](Sprint-backlog-2)
* [Iteration 3](Sprint-backlog-3)
* [Iteration 4](Sprint-backlog-4)
* [Iteration 5](Sprint-backlog-5)
* [Iteration 6](Sprint-backlog-6)
* [Iteration 7](Sprint-backlog-7)
* [Iteration 8](Sprint-backlog-8)

## Testdokumentation
[Testspecifikation](Testspecifikation)  
[Testrapport](Testrapport)

## Källkod
[Källkod](https://github.com/ProfessorPotatis/life-squared-project)

## Körbar version
[Liveversion](https://207.154.220.135/)  
Användarnamn: TestUser  
Lösenord: Hej123  
Eller registrera ny användare!

## Demonstrationsfilm
[Demonstrationsfilm](https://youtu.be/ToD0Cl8easE)

## Post mortem
[Post mortem](Slutrapport)



## Kända buggar
* På användarsidan: Uppladdningsknappen syns fortfarande efter att ha blivit klickad på. Vilket gör att användaren kan ladda upp mer än en bild och text per mål.
* Splashscreen på iOS fungerar inte.
* Ikon på iOS fungerar inte.
* Chatten fungerar inte i webbläsarna Edge och IE. Stödjer inte templates.
* I chatten: "Connected users"-listan uppdateras först när det dyker upp ett meddelande i chatten och inte direkt när en användare ansluter till chatten.
* I chatten: "Connected users"-listan fortsätter att innehålla användare som har disconnectat från chatten.