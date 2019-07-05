# Användningsområde
En radiobutton(radiogroup) används då endast ett av förbestämda alternativ är valbart till skillnad från checkbox där flera eller alla alternativ är valbara. 

Radiobuttons används främst om alternativen är färre än 5. Är alternativen fler än 5 används istället en dropdown select.
Vid de tillfällen det finns ett rekommenderat alternativ av de valbara kan det vara bättre att använda en dropdown select istället för radiogroup.

## Acceptanskriterier
- Temas inte
- 

_Tillgänglighetskrav_
- Space: Markerar den fokuserade radioknappen om den inte redan är markerad.
- Högerpil och Pil ner: Flyttar fokus till nästa radioknapp i gruppen, avmarkerar den tidigare fokuserade knappen och markerar den nyfokuserade knappen. Om fokus ligger på den sista knappen flyttas fokus och markering till den första knappen.
- Vänsterpil och Pil upp: Flytta fokus till föregående radioknapp i gruppen, avmarkera den tidigare fokuserade knappen och markera den nyfokuserade knappen. Om fokus ligger på den första knappen flyttas fokus och markeringtill den sista knappen.
- Om ingen av radioknapparna är markerade ställs in fokus på den första radioknappen i gruppen
- Om en radioknapp är markerad ställs fokus på den markerade knappen



- The radio buttons are contained in or owned by an element with role radiogroup .
- Each radio button element has role radio .
- If a radio button is checked, the radio element has aria-checked set to true. If it is not checked, it has aria-checked set to false.
- Each radio element is labeled by its content, has a visible label referenced by aria-labelledby , or has a label specified with aria-label .
- The radiogroup element has a visible label referenced by aria-labelledby or has a label specified with aria-label .
- If elements providing additional information about either the radio group or each radio button are present, those elements are referenced by the radiogroup element or radio elements with the aria-describedbyproperty.

![Dropdown-Checkbox Copy 4](https://user-images.githubusercontent.com/33897418/60698673-d71f4080-9ef0-11e9-874c-e67016f9f146.jpg) <br>


