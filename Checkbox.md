# Användsningsområden
Checkbox används vid tillfällen där användaren kan göra ett eller flera val som oftast inte är obligatoriska i sin kontext. 
<br>
Vid mindre än 5 alternativ är det att föredra att använda checkboxar istället för en dropdown.<br>
<br>
Få alternativ:<br>
![Dropdown-Checkbox](https://user-images.githubusercontent.com/33897418/58937937-17fe2b00-8774-11e9-9dc7-c74b2719a5ba.jpg)<br>

För tydligare tillhörighet skall checkbox sammanställas vertikalt och inte horisontellt.<br>

Vertikal vs horisontell uppställning:<br>
![Vertikal-Horisontell](https://user-images.githubusercontent.com/33897418/58937938-17fe2b00-8774-11e9-80fa-63ed80c6549a.jpg)<br>

# Kravspecifikation
- Checkbox är 16x16 px innan brytgräns
- Checkbox är 20x20 px efter brytgräns
- Checkbox följer inte tema
- Checkbox har aktiv, inaktiv, vald aktiv, vald inaktiv, fokusstates<br>
<br>
![Checkbox-States](https://user-images.githubusercontent.com/33897418/58942688-8811ae80-877e-11e9-9700-0fb7fc1bae77.jpg)<br>

_Tillgänglighetskrav_
- Space/enter ändrar status på checkbox
- Checkbox har tabstop på gruppen (checkbox + label läses upp av narrator)
- Det tabstop finns på inaktiv checkbox
- Checkbox har rollen "checkbox"
- The checkbox has an accessible label, preferably provided by a visible label associated using aria-labelledby.
- When checked, the checkbox element has state aria-checked set to true.
- When not checked, it has state aria-checked set to false.
- If a set of checkboxes is presented as a logical group with a visible label, the checkboxes are included in an element with role group that has the property aria-labelledby set to the ID of the element containing the label.
- If the presentation includes additional descriptive static text relevant to a checkbox or checkbox group, the checkbox or checkbox group has the property aria-describedby set to the ID of the element containing the description.


