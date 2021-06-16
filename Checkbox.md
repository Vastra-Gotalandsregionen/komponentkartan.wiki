# Användningsområden
Checkbox används vid tillfällen där användaren kan göra ett eller flera val som oftast inte är obligatoriska i sin kontext. Checkbox kan leva för sig själv och i andra sammanhang, exempelvis dropdown select och modal.
<br><br>
**Vid färre än 5 alternativ är det att föredra att använda checkboxar istället för en dropdown.<br>**
<br>
Få alternativ:<br>
![Dropdown-Checkbox](https://user-images.githubusercontent.com/33897418/58937937-17fe2b00-8774-11e9-9dc7-c74b2719a5ba.jpg)<br>

För tydligare tillhörighet rekommenderas att checkboxen sammanställas vertikalt och inte horisontellt.<br>

Vertikal vs horisontell uppställning:<br>
![Vertikal-Horisontell](https://user-images.githubusercontent.com/33897418/58937938-17fe2b00-8774-11e9-80fa-63ed80c6549a.jpg)<br>

# Kravspecifikation
- Checkbox är 16x16 px innan brytgräns
- Checkbox är 20x20 px efter brytgräns
- Checkbox följer inte tema
- Checkbox har aktiv, inaktiv, vald aktiv, vald inaktiv, fokusstates<br>
<br>

_Tillgänglighetskrav_
- Space/enter ändrar status på checkbox
- Checkbox har tabstop på gruppen (Checkbox + label läses upp av narrator)
- Det tabstop finns på inaktiv checkbox
- Checkbox har en intern div vars roll är satt till checkbox.
- Förutom rollen så används attributen: 
  - attr.aria-disabled (inaktiv/aktiv)
  - attr.aria-checked (kryssad/ej ikryssad)
  - attr.aria-labelledby
- Om en uppsättning checkboxar presenteras som en logisk grupp med en synlig etikett, inkluderas checkboxarna i ett element med rollgrupp som har egenskapen aria-labelledby med ID för elementet som innehåller etiketten.
- Om presentationen innehåller ytterligare beskrivande statisk text som är relevant för en checkbox eller checkboxgupp, har checkboxen eller checkboxgruppen egenskapen aria-describedby inställd på ID för elementet som innehåller beskrivningen.
<br>

![Checkbox-States](https://user-images.githubusercontent.com/33897418/58943138-6a911480-877f-11e9-99f5-84227948e369.jpg)