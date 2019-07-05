# Användningsområde
Modaler är en form av dialogruta som används när en kritisk handling behöver någon form av bekräftelse exempelvis arkivera underlag, ta bort användare, editera enhetsinformation mm. I en modal måste ett alternativ väljas, avbryt/spara för att kunna stänga den modalen.


## Acceptanskriterier
- Innehåll i modalen följer tema
- Modalen skall anpassas efter textinnehållet i höjd
- Skall låsa applikationen och mörka bakgrunden (svart bakgrund som är 65% transparent) 
- En modal skall alltid ha en rubrik (med marginaler enligt skiss)
- En modal skall alltid ha knappar och placeras i nedre kant (enligt skiss)
- Innehållet skall ha rätt avstånd till rubrik, knappar och kanterna enligt skiss
- Knapparna ska kunna vara inaktiva och aktiva
- Modalen får minst vara 450 px och max 1080 x px i stora lilla läget. I det stora läget är minsta 500 px och det största 1130 px.
* Bredden på modalen kan ändras till valfri bredd mellan den minsta och den största bredden. 
* Padding och margin inom modalen beter sig som innan, alltså förändringen vid brytgränsen: padding-top på hela contentet (30/38px) samt margin-bottom på titeln (30/32px).


**Acceptanskriterier**
* Det går att sätta en bredd på modalen enligt ovan.
* Default är den minsta storleken. 

_Tillgänglighetskrav_<br>
När en modal öppnas flyttas fokus till ett element i dialogrutan. Se nedan om initial fokusering.
- Tab:
  - Flyttar fokus till nästa element i dialogrutan.
  - Om fokus ligger på det sista tabbara elementet inuti dialogrutan, flyttas fokus till det första tabbara elementet inuti dialogrutan.
- Shift + Tab:
  - Flyttar fokus till föregående element i dialogrutan.
  - Om fokus ligger på det första tabbara elementet inuti dialogrutan, flyttas fokus till det sista tabbara elementet inuti dialogrutan.


- The element that serves as the dialog container has a role of dialog.
- All elements required to operate the dialog are descendants of the element that has role dialog.
- The dialog container element has aria-modal set to true.
- The dialog has either:
-- A value set for the aria-labelledby property that refers to a visible dialog title.
-- A label specified by aria-label.

Optionally, the aria-describedby property is set on the element with the dialog role to indicate which element or elements in the dialog contain content that describes the primary purpose or message of the dialog. Specifying descriptive elements enables screen readers to announce the description along with the dialog title and initially focused element when the dialog opens.
