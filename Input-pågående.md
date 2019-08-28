# Avnändningsområde
Inputkomponenten används vid alla tillfällen då någon form av inmatning sker. Input finns i två storlekar men det går att definiera egen storlek vid behov. Vid egen definition av storlek på inputfält är det viktigt att komma ihåg att man definierar storlek före och efter brytgräns.
![Input Copy](https://user-images.githubusercontent.com/33897418/63164950-42991980-c02a-11e9-890f-9cd5c29f8f40.jpg)<br>

![Input](https://user-images.githubusercontent.com/33897418/63164955-43ca4680-c02a-11e9-9841-2bcdee31fcab.jpg)<br>

# Acceptanskriterier
* Inputfält temas inte
* Har en fast höjd på 30 px
* Finns i två storlekar
Liten<br>
* 160 px i bredd innan brytgräns
* 180? px i bredd efter brytgräns
Stor<br>
* 270 px i bredd innan brytgräns
* 287 px i bredd efter brytgräns
* Det är möjligt att definiera egen bredd vid behov
* Det går att visa felmeddelande i anknytning till input
* Det går att sätta validering på inputfältet(Nödvändigt att ha med fördefinierade valideringar eller är det upp till resp projekt?)
  * Maxlängd
  * Obligatorisk
  * Endast siffror
  * Endast bokstäver
  * Format
* Readonlyläge finns för input
* Vid readonly visas innehåll utan “ram”
* Möjlighet att höger och vänsterställa innehållet i inputfältet
* Flexibel suffix

_Tillgänglighetskrav_
* Det går att fokusera på ett inaktivt inputfält
* Readspeaker läser upp etikett och den information som förväntas fyllas i inputfält
* Arialabels?
