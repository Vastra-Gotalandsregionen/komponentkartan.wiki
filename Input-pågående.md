# Avnändningsområde
Inputkomponenten används vid tillfällen då någon form av inmatning sker. Input finns i två defaultbredder men det går att definiera egen storlek vid behov. Vid egen definition av storlek på inputfält är det viktigt att komma ihåg att man definierar storlek före och efter brytgräns. <br>
<br>
Ett inputfält ska indikera vad för typ av inmatning som ska ske. Om inputfältet har en maxgräns på 4 siffror ska användaren också kunna se detta på bredden av inputfältet. Detta betyder inte att alla ska inputfält ska anpassas efter exakt antal tecken utan det kan istället också vara en visuell avvägning för att skapa ett mer konsekvent och lugnare flöde. 
![Input](https://user-images.githubusercontent.com/33897418/63841400-05fee380-c983-11e9-85a4-6cb97266e4b2.jpg)<br>

![Input](https://user-images.githubusercontent.com/33897418/63164955-43ca4680-c02a-11e9-9841-2bcdee31fcab.jpg)<br>

# Acceptanskriterier
* Inputfält temas inte
* Har en fast höjd på 30 px
* Finns i en defaultstorlek
  * 270 px i bredd innan brytgräns
  * 287 px i bredd efter brytgräns
* Det är möjligt att definiera egen bredd på inputfältet vid behov
* Det går att visa felmeddelande i anknytning till input
* Det går att sätta validering på inputfältet exempelvis:
  * Maxlängd
  * Obligatorisk
  * Endast siffror
  * Endast bokstäver
  * Format
* **Readonlyläge finns för input** vet inte än hur vi gör med readonly
* Det finns ett inaktivt läge för input
* Vid readonly visas innehåll utan “ram”
* Möjlighet att höger och vänsterställa värdet i inputfältet
* Det är valbart att visa suffix och prefix, höger och vänsterställd, default suffix med högerställt värde, prefix med vänsterställt värde
* Det är valbart att lägga till etikett till inputfältet default är att etikett kommer med inputfältet


_Tillgänglighetskrav_
* Det går att fokusera på ett inaktivt inputfält
* Readspeaker läser upp etikett, ev placeholdertext och typ av värde som ska matas in
* Inputfält har tabstop

