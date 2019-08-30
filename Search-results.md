# Användningsområden
_Search results_ är en lista som kan användas tillsammans med en _Input_ eller _Filter textbox_ och fälls ut för att visa valbara alternativ. Den är en bra hjälp för användaren för få återkoppling vid val ur ett stort antal alternativ.

Det finns möjlighet att lägga till en stödjande text överst i listan, för att förtydliga att alla träffar inte listats och att användaren behöver specificera sin sökning ytterligare.

### Bra att veta
Kallas ibland Auto complete i andra designsystem. Tillsammans med textfält kallas den Combobox.

![Search result@2x](https://user-images.githubusercontent.com/24866102/63856200-58e79380-c9a1-11e9-8897-d5fc418411a1.png)
![Search result](https://www.dropbox.com/s/jms2e6w3ar0wl4t/Buggar%20i%20Komponentkartan%3F%3F.mov?dl=0)

# Kravspec
* Alternativ visas som enkla rader eller med en stödjande extrarad. En lång alternativtext visas på flera rader.
* Markering visas som en rektangel i vänsterkant på hela resultatträffen, oavsett antal rader.
* _Search result_ är 330 px bred i stora och lilla storleken.
* Sökresultatet visas under sökfältet/input.
* Scroll visas då listan överstiger x träffar både i lilla och stora storleken.
* Om sökningen ger för många (fler än xx) träffar, så visas endast de 25 första.
* Det är upp till implementatören att utforma den övre stödtexten.
* Det är upp till implementatören vad som händer då inga träffar finns, detta beror på system och situation

## WCAG
* Space och Enter väljer fokuserat val.
* Piltangenter navigerar i listan.
* Piltangenter loopar runt då listans slut nås. _Detta är inkonsekvent mot hur Dropdown select har implementerat en Listbox_
* Enter, mellanslag eller klick på ett alternativ i listan väljer och stänger _Search results_.
* Tab stänger _Search results_ utan att göra ett val och fokus flyttar till nästa sak i tab-ordningen.
* Escape stänger _Search results_ utan att göra ett val, fokus förblir på textrutan.
