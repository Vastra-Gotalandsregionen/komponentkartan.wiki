## Användningsområden
En Action panel är en container som kan öppnas eller stängas på en sida, oftast på grund av att användaren har interagerat med en annan komponent (button, checkbox, osv.). Action panelen är deklarativt och innehållet är valfritt, men som namnet antyder är tanken att den ska användas till att fånga användarens uppmärksamhet till en eller flera actions som den kan välja att genomföra. Om dessa actions är kritiska/obligatoriska rekommenderas istället att använda en [Modal dialog](https://github.com/Vastra-Gotalandsregionen/komponentkartan/wiki/Modal-dialog)

En Action panel kan användas med fördel tex. när användaren vill lägga till en rad i en [grid](https://github.com/Vastra-Gotalandsregionen/komponentkartan/wiki/Grid). Rekommendation är att Action panelen ska öppnas direkt över den tillhörande gridden. 
<br>
<br>
![Action panel redo för inmatning](https://user-images.githubusercontent.com/45225935/144624034-a8e0754b-f44b-40bc-9a9f-527e8294d2b2.png)
<br>
<br>
I fall där det saknas direkt visuell feedback för användaren om att deras handling lyckades, ska Action panelen visa ett "success [notification](https://github.com/Vastra-Gotalandsregionen/komponentkartan/wiki/Notification-(under-utveckling))" som i följande exempeln. Implementatören kan sedan bestämma utifrån kontext om panelen ska persistera tills användaren aktivt stänger den, eller om den ska försvinna så fort användaren navigerar bort eller att fokus flyttas.   
<br>
<br>
![Success notification](https://user-images.githubusercontent.com/45225935/144624056-6c1bdb87-c700-4e77-8ac2-d33f26ecc7bb.png)
<br>
<br>

## Kravspecifikation
- Action panelen har en bred på 1100px under brytgränsen och 1170 över brytgränsen.
- Action panel ska ha en rubrik 
- Stäng knappen (krysset) är valbar


## Tillgänglighetskrav

