# Användningsområde 
Datumväljare används för att välja ett datumintervall eller ett specifikt datum i formulär eller sökningar. Datumväljaren kan användas för att välja ett komplett datum, en månad eller ett år. Ofta finns någon begränsning i vilka datum som är tillåtna för det specifika användningsområdet.

Datumväljaren består av ett inmatningsfält för att skriva in datum och en knapp som öppnar en popup-kalender med datum som kan väljas. Det går att hoppa mellan dag, månad och år i popup-kalendern. Det är rekommenderat att låta användarna skriva in datum från tangentbordet eftersom det snabbar upp interaktionen. 
Datumväljaren accepterar flera format på datum, men det finns en platshållare i inmatningsfältet som är tänkt att leda användaren till att mata in på det snabbaste formatet – ÅÅMMDD. Om användaren matar in ett format som inte accepteras ges ett felmeddelande. 

BILD!

# Kravspecifikation
* Datumväljaren följer färgtema
* Under brytgränsen är datumväljaren ??
* Över brytgränsen är datumväljaren ??
* Datumväljaren består av ett litet inmatningsfält (input) och en knapp för att öppna popup-kalendern

* Förvalt är att textinmatning av datum tillåts. Vid klick på kontrollen ställer sig markören i textfältet.  
* Det är möjligt att konfigurera så att textinmatning inte tillåts. Vid klick på kontrollen öppnas popup-kalendern

* Felmeddelande ges om ogiltigt datumformat matas in. Inget datum väljs.
* Standard är att det valbara intervallet är oändligt, alltså att max- och mindatum är inte är fördefinierade





   * När inputfältet är fokuserat, kan man börja skriva in text (som förväntat i input). Placeholder visas tills användaren skrivit in något.
   * Inputfältet innehåller en placeholdertext (inaktiv färg) som hintar om vilket format som förväntas. För datum är det ÅÅMMDD
      * När vi listat ut vilket datum som menas, så skrivs det ut som 'ÅÅÅÅ-MM-DD' alternativt 'månad ÅÅÅÅ'/'mån. ÅÅÅÅ', eller 'ÅÅÅÅ'
* Alternativ i kalenderdropdown kan ha states: inactive, current (idag/denna månad/detta år), selected, focused och hover. Samma som innan, kontrollera så att alla finns med.
* Hover på texten i "headern" gör så att texten blir fet. Står det januari 2019 blir det **januari 2019** på hover
* **NY** Val av datum väljer och stänger kalender
* **NY** Växer vid brytgräns
* **NY** Man kan sätta min och maxdatum och startvärde
* **NY** Om inget datum är valt ska kalenderns position vara på dagens datum. Om idag ej ligger inom max/min, visas den första vy som innehåller valbara datum.
* States inaktiv gör att datepickern kan fokuseras men inte öppnas. Ramen inaktiv färg, bg sätts till default bg-färg. Texten står kvar (Default eller exempeltext).
* Readonly gör att datepickern kan fokuseras men inte öppnas. Ram och "knapp försvinner". Texten står kvar (Default eller exempeltext)
* Det visas 9 år, innevarande år är i mitten
* **NY** Vid klick på kalenderdropdownens bakgrund "försvinner" fokus. Det är möjligt att använda piltangenterna för att börja navigera bland alternativen igen.

### WCAG
* **NY** En rubrik kan kopplas till datepickern, likt lösningen i Dropdown select #161551234 När datepickern är i fokus, läser skärmläsaren:
   * **NY** Om den saknar rubrik: Läs placeholdertext.
   * **NY** Om den har en rubrik, läses både rubrik och innehåll.
*  **NY**  I exempelsidan (under tillgänglighet) ges instruktionen att skriva default-texten så att den passar för denna uppläsning av det som är defaulttext och att rubriken används för uppläsning i det fall det finns.

*Tangentbordsnavigering*
* När datepicker-kontrollen är fokuserad och man trycker Enter öppnas en dropdownmeny med val av datum (eller månad eller år beroende på vad man valt att visa) och fokus flyttas till till dagens datum/närmsta valbara/valt datum
   * (Tidigare öppnade Space datepickern. Space är reserverad för val i Dropdown select, för konsekvent interaktion så öppnar den här inte datepickern)
* Escape stänger dropdown utan förändring och fokus hamnar på datepickerkontrollen
* Piltangenterna används för att navigera mellan olika alternativ i kalenderdropdownen 
  * Om man når slutet på en rad hoppar man till nästa/föregående datum. 
  * Är det första/sista valet navigeras man till föregående/nästkommande period. "Nästa" alternativ är valt, ex. från 31 jan kommer man till 1 feb, mars till april, 2018 till 2019 osv.
  * Om man går uppåt eller nedåt utanför sidan, fortsätter man i den kolumnen som man var i när perioden byts
* Pageup och pagedown skiftar månad, men behåller samma nummer på dag
* Alt + pageup/down skiftar år, men behåller samma månad och nummer på dag, om det medges av min/max-värde.
* Enter väljer ett alternativ och stänger dropdown
* **NY** Home flyttar fokus till den första alternativet i vyn
* **NY** End flyttar fokus till den sista alternativet i vyn
* Tab stänger dropdown utan förändring och flyttar fokus till nästa element
* Inaktiva datepickers ska gå att fokusera men Enter gör inget
* **NY** Tangentbordsnavigering på dagar som inte ingår den aktuella visade månaden ska gå automatiskt till månaden och leda till dagen i nästa eller föregående månad.
* **NY** Vid övergång mellan aktivt och inaktivt läge skall den animeras med fade.
* **NY** I readonly visas samma text, men ram försvinner.
* **NY** Om inget är valt i readonly/låst-läge skall det vara blankt (vit yta)

## Acceptanskriterier
* Det finns en komponent för att välja dag, månad och år.
* Det går att mata in datum med hjälp av tangentbordet.
* Datepickern accepterar flera format för dag, månad och år
  * I siffror:  ÅÅÅÅ-MM-DD, ÅÅ-MM-DD, ÅÅÅÅMMDD, ÅÅMMDD, ÅÅÅÅ MM DD, ÅÅ MM DD
  * I text: mån ÅÅÅÅ, mån. ÅÅÅÅ, månad ÅÅÅÅ (och motsv med ÅÅ)
* Det går att konfigurera datepicker så att det bara går att välja datum/månad från kalendervyn (inte mata in med tangentbord) 
* Det går att konfigurera datepicker så att endast en viss nivå väljs, alltså datum, månad eller år
* Det går att från datumvyn klicka på texten för månad och zooma ut till en månadsväljare (och sedan tillbaka)
* Det går att från månadsvyn klicka på året och zooma ut till en årsväljare (och sedan tillbaka)
* Placeholdertext följer "zoom-level" så om man valt tex att bara visa månader kommer förväntat format följa med
* Om ett ogiltigt värde matas in inget val att göras, felmeddelande visas.
* Ett exempel ska finnas på komponentkartan
* **NY** Man ska kunna lägga in datepicker i angular reactive forms
* **NY** Använda Angular Validators och fungera och se ut som innan.
* **NY** Man ska kunna använda validator.required
* **NY** Det ska finnas en beskrivning exempel på datepicker i "Reactive forms exempel" i komponentkarta-demo


## Tillagda krav hämtade från tidigare datepicker/monthpicker
#147994291 Datepicker allmänt
#148128269 Monthpicker allmänt
#151839369 Felmeddelanden
#151670478 Lås till Read only och lås upp
#153406819 Angular reactive forms
#156842285 WCAG
