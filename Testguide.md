Det är beslutat att innan en features släpps måste den först bli accepterad och testad. Detta betyder att QA behöver utföra tester redan på en feature branch-nivå för vardera story. Detta för att minimera risker vid publicering men även att minska antalet minor releases som utförs.

# Table Of Contents
1. [Nödvändig förutsättning](#nödvändig-förutsättning)
2. [Installera Angular CLI](#installera-angular-cli)
3. [Arbeta på branches](#arbeta-på-branches)
    1. [Skapa lokal kopia](#skapa-lokal-kopia)
    2. [Arbeta med feature-branches](#arbeta-med-feature-branches)

# Nödvändig förutsättning
Användaren behöver följande för att kunna påbörja testning på branches. Installera om något av följande saknas:

- [ ] [VS Code](https://code.visualstudio.com/download)
- [ ] [node](https://nodejs.org/en/download/)
- [ ] [Git](https://git-scm.com/downloads)

# Installera Angular CLI
För att köra applikationen behöver vi Angular CLI installerat på datorn. Gör följande:
- [ ] Öppna VS Code
- [ ] Öppna terminalen  **(CTRL + Ö)**
- [ ] skriv: `npm install -g @angular/cli`

# Arbeta på branches

## Skapa lokal kopia
- [ ] Skapa en mapp: _C:/repository_.
- [ ] Öppna VS Code och tryck på "File" uppe till vänster, välj "Open Folder"
- [ ] Markera _C:/repository_ och tryck "Välj mapp"

Nu när du har skapat mapp för repository, behöver du skapa en kopia av repot, som kommer hamna under _C:/repository_.
- [ ] Börja med att öppna terminalen. **(CTRL + Ö)**
- [ ] Skriv `git clone https://github.com/Vastra-Gotalandsregionen/komponentkartan.git` i konsolen
- [ ] Öppna _C:/repository/komponentkartan_ med VS Code.
- [ ] Öppna terminalen och skriv `npm install`.

Du ska nu vara redo för att arbeta på lokala branches. För att verifiera, kan vi testa genom att öppna sidan lokalt:
- [ ] Öppna terminalen och skriv `ng serve --open`.

## Arbeta med feature-branches
Du har nu allt som behövs för att jobba med feature branches.

Namnet på feature-branchen ska finnas på storyn i pivotal.

- [ ] Öppna terminalen
- [ ] Skriv `git fetch`
- [ ] Skriv `git checkout [namn-på-feature-branch]`

För att öppna applikationen:
- [ ] Skriv `ng serve --open`, applikationen kommer vara tillgänglig på [http://localhost:3000/](http://localhost:3000/)