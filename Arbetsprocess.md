För att driva arbetet framåt med komponentkartan finns en [Huvudprocess](#Huvudprocess) med olika möten för att fatta beslut om vad som skall göras. Dessa möten benämner vi som [Teknikmöten](#Teknikmöten) och [Designmöten](#Designmlten).
Möten hålls varje vecka, med Designmötet på måndagar, och Teknikmötet på fredagar. Förslag kan tas fram på båda möten. På teknikmöten kommer ofta förslag av refaktoreringskaraktär, eller nya egenskaper på komponenter eller hjälpkod som gör nyttjandet lättare. På Designmöten kommer förslag kring ny funktionalitet, visuellt utryck, som behövs för att bygga nya saker längre fram, eller återkoppling ifrån användartester.  Buggar skrivs hela tiden av testare eller designers/utvecklare och blandas in i backloggen. Teknikmötet har som huvudsyfte att synka utvecklingen om flera jobbar samtidigt, samt refina och spela stories.

Det är viktigt att alla som använder komponentkartan (både Designer, Testare och Utvecklare på VGR) känner sig delaktiga och kan påverka produkten. Det är i huvudsak på Teknik-, och Design- möten som man deltar om man vill påverka. Man kan alltid ta en bugg eller story, helst i priorieringordningen i backloggen på det aktiva projektet (se under https://github.com/Vastra-Gotalandsregionen/komponentkartan/projects). Stories har 3 olika storlekar Small, Medium och Large. Small är tanken att man kan plocka ganska snabbt, medium och large kräver mer tid (antagligen en dag eller flera). Så har man tid över och vill hjälpa till kan man alltid prata med produktägaren och ta en story i backloggen.

För att ytterligare snabba på arbetet med småsaker (kan vara en visuell fix eller en bugg som är liten och enkel att fixa, eller en ny property som behövs för att lösa ett problem) så föreslås även ett [Snabbprocess](#Snabbprocess)-spår för att rätta saker när man jobbar i respektive projekt som använder komponenterna. Om du är osäker, kika på Processkartan nedan, och är du fortsatt osäker på hur du skall gå till väga, kontakta produktägaren (Anders) på mail/slack så reder vi ut det ihop.

### Huvudprocess
![](https://github.com/Vastra-Gotalandsregionen/komponentkartan/blob/master/design/main_process.png)

### Teknikmöte
En timme/vecka deltar en utvecklare från varje team (Vårdvalstemet, Köpt vård, VEP och Privera) där vi har fokus på att gå igenom och diskutera tekniska frågor som exempelvis, refaktorering, ny funktionalitet eller hur man använder komponenter i respekive projekt. Under dessa möten har vi en varierande agenda blandat med genomgång av storys (för refinement), tekniska förbättringar och andra tekniska frågor. 

### Designmöte
En timme/vecka deltar UX designers från respektive projekt där vi diskuterar designrelaterade frågor, vad som händer i respektive projekt, vad som kommer i respektive projekt framåt och generella mönster eller förslag på nya komponenter eller återkoppling från användartestning i respektive projekt.

Det diskuteras också eventuella nya komponenter som ska finnas i biblioteket och ser över respektive applikation om den nya komponenten behövs i biblioteket, om komponenten är systemspecifik eller om det går att uppfylla samma behov med redan befintliga komponenter.


### Snabbprocess
* Om du hittar en bugg eller något som du behöver få fixat för att komma vidare, släng då ett meddelande i slack-kanalen (#komponentkartan) för att visa problemet och din föreslagna lösning. 
* Kolla om det inte är några synpunkter, gör fixen den för att komma vidare i ditt arbete.
* Skriv en story om det här på github: 
  * Assigna den till dig själv. 
  * Sätt label <code>state: planned</code> + <code>state: ready-for-dev</code> 
  * Dra in den i aktuellt projekt här på  github så att man kan följa på github om vad som ändrats.
* Se till att din bugfix är isolerad, dvs comitta bara fixen och inte massa annat så att man lätt kan rulla tillbaka om något skulle vara problematiskt. 
* När du checkar in glöm inte att skriva releasenotes i changeloggen. Samt dra din github-issue till done, samt sätt taggen <code>state: ready-for-test</code>
* Om du känner dig ovan vid att jobba i komponentkartan, ta då tag i någon av utvecklarna som jobbat mycket med kartan. Ju fler som känner sig hemma i kodbasen och kan hjälpa till desto bättre. Glöm inte heller att kika på [DoD](https://github.com/Vastra-Gotalandsregionen/komponentkartan/wiki/DoD) om vad man förväntas göra då man ändrar i koden.

Se detaljerat flöde för snabbprocessen här: 
![quick_process](https://github.com/Vastra-Gotalandsregionen/komponentkartan/blob/master/design/quick_process.png) 


### Detaljerad process för utvecklare
Här beskrivs hur vi jobbar med github och vilka dokument du bör följa när du utvecklar efter en story i komponentkartan. För att jobba i komponentkartan måste det finnas en story som är taggad som <code>ready-for-dev</code>
det kan bara skapas storys med denna label igenom antingen [Huvudprocess](#Huvudprocess) eller [Snabbprocess].(#Snabbprocess)
Länk till [DoD](https://github.com/Vastra-Gotalandsregionen/komponentkartan/wiki/DoD)
![dev_process](https://github.com/Vastra-Gotalandsregionen/komponentkartan/blob/master/design/dev_process.png) 

### Detaljerad process för granskning
När en story är utvecklad skall produktägaren och den som skrivit storyn granska och se att det verkar enligt tänkt beteende och utseende.  
![approval_process](https://github.com/Vastra-Gotalandsregionen/komponentkartan/blob/master/design/approval_process.png) 


### Detaljerad process för testare
Här beskrivs hur vi jobbar med github och vilka dokument du bör följa då du testar en story
[Testguide](https://github.com/Vastra-Gotalandsregionen/komponentkartan/wiki/Testguide)
![test_process](https://github.com/Vastra-Gotalandsregionen/komponentkartan/blob/master/design/test_process.png) 

