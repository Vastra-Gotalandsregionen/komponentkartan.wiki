## NY DoD - för utvecklare
- Det ska vara testat i både stora och lilla läget (över och under 1366 i webbläsarens bredd).
- Det ska vara testat för minst IE, Chrome och Edge.
- GUI’t är avstämt med UX (Johanna/Torin/Rebecca/Louise), för att hitta och hantera 
småförändringar.
- Dra in master i featurebranch
- Förändringar i koden granskas av åtminstone en annan utvecklare (parprogrammering och/eller kodganskning). Syftet är bättre kodkvalitet med avseende på buggar och förvaltningsbarhet. 
- Changelog är uppdaterad (changelog.md)
- Sätt story som "Deliver"
- Testare (Hamid) är meddelad om att featurebranch är redo att testas genom att story taggas med "readyfortest"
- Ändringar gjorda i komponenter gällande API eller annat skall vara uppdaterat i dokumentationen
- Befintliga enhetstester fungerar och underhållna vid behov (nya vid behov, irrelevanta tester rensade)

### Efter test
- Master eller en nextbranch är uppdaterad med featurebranch
- Anna sätter story som "delivered" när story är testad OK, annars tillbaka till "started"

### Release produktion DoD
- Publicera release-paket till NPM
