## DoD - för utvecklare
- Story taggas med <code>state: ready-for-dev</code>, samt assigna dig själv till den så vi ser vem som jobbar. Se till att storyn ligger i aktiva projektet (https://github.com/Vastra-Gotalandsregionen/komponentkartan/projects) och dra in det till i "Development in progress" kolumnen.
- Det ska vara testat i både stora och lilla läget (över och under 1366 i webbläsarens bredd).
- Det ska vara testat för minst IE, Chrome och Edge.
- GUI’t är avstämt med UX (Rebecka/Torin/Rebecca/Louise/Fredrik/Liza), för att hitta och hantera 
småförändringar.
- Dra in master i featurebranch
- Förändringar i koden granskas av åtminstone en annan utvecklare (parprogrammering och/eller kodganskning). Syftet är bättre kodkvalitet med avseende på buggar och förvaltningsbarhet. 
- Changelog är uppdaterad (changelog.md)(https://github.com/Vastra-Gotalandsregionen/komponentkartan/blob/master/CHANGELOG.md)
- Skapare av storyn + produktägare är informerad om att det finns något att godkänna, taggen <code>state: ready-for-approval</code> sätts på storyn. När det är godkänt och verkar ok kan man påbörja testning.
- Testare (för närvarande Johan) är meddelad om att featurebranch är redo att testas genom att story taggas med <code>state: ready-for-test</code>
- Ändringar gjorda i komponenter gällande API eller annat skall vara uppdaterat i dokumentationen (https://github.com/Vastra-Gotalandsregionen/komponentkartan-demo)
- Befintliga enhetstester fungerar och underhållna vid behov (nya vid behov, irrelevanta tester rensade)

### Efter test
- Master eller en nextbranch är uppdaterad med featurebranch
- Testare sätter taggar story <code>state: done</code> när story är testad OK, annars taggas den återigen till <code>state: ready-for-dev</code> och sätter tillbaka den till utvecklaren. I båda fall tas taggen <code>state: ready-for-test</code> bort.

### Release produktion DoD
- Publicera release-paket till NPM:

1. Uppdatera versionen i projects/komponentkartan/package.json
2. Commit och pusha med meddelande likt "Release 8.1.3"
3. Skapa tagg med release-versionen
4. Kör 'npm run publish-stable' eller 'npm run publish-dev' utifrån vad din story behöver
4a. Om du inte är inloggad: Kör npm login (fråga komponentkartans utvecklare om user/pass)
5. Gå till komponentkartan-demo-repot
6. Uppdatera till nya komponentkartan-versionen
7. Lägg till ändringar som ska visas på demo-sidan
8. Commit och push
9. Kör 'npm run release-gh'

