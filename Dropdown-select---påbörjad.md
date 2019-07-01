# Användningsområden
En dropdown används främst vid många alternativ och det är möjligt att låta användaren endast välja ett alternativ i dropdown select eller flera. Om alternativen är fler än 20 så visas även ett sökfält i dropdown select som gör det enklare att hitta bland alternativen. Detta gäller både för dropdown select multi och dropdown select enkel.
<br>

![Dropdown-checkbox](https://user-images.githubusercontent.com/33897418/58960596-cb344780-87a7-11e9-9e3a-3fa674c44839.jpg)
<br>

![Openclosed](https://user-images.githubusercontent.com/33897418/60416230-94eabc00-9bdd-11e9-971e-19429197bea9.jpg)<br>
Öppen och stängd dropdown<br>

![Dropdowntabortval](https://user-images.githubusercontent.com/33897418/60423224-029ee400-9bee-11e9-85dc-6b8dbd7871dc.jpg)<br>

# Kravspecifikation
- Följer tema
- Finns i två storlekar<br>
*Liten*<br>
  - X px i bredd innan brytgräns
  - X px i bredd efter brytgräns<br>
*Stor*<br>
  - 270 px i bredd innan brytgräns
  - 287 px i bredd efter brytgräns
- Vid fler än 20 alternativ i dropdown visas sökfält
- Sökfältet i dropdownen filtrerar alternativen allteftersom användaren fyller i sökordet
- Listan tillhörande dropdown skall ha en maxhöjd och innan dess anpassa sig till antalet alternativ i listan
  - Dropdownen växer aldrig mer än 390 px (i stor) / 364 px (i liten) i höjd, därefter visas en scrollbar och en gradient i nederkant som indikerar på att det finns fler alternativ än vad som visas i listan.
- Scrollbar i listan skall visas när det finns mer items i listan än vad som finns plats (dvs fler än 8)
- Hover över val i dropdown gör att alternativ blir fetmarkerad med markerad vänsterlinje som i min sida menyn 4x30 px 
- Alternativ kan visas på flera rader
- Vid klick varsomhelst utanför dropdownen stänger dropdown
- Sista synliga raden i listan skall *dimmas* enligt skiss när scrollbaren syns
- Vid ett val i dropdown enkel och multi så visas 
- Det finns möjlighet att konfigurera egen placeholdertext i dropdown, defaulttext är "Välj"
- Om inget alternativ finns valt så visas ingenting vid readonly
- Långa alternativnamn radbryts(aldrig vid hover)
- Fokus på och i dropdown visas med 3 px blå markering

### Specifika krav för dropdown enkel:
- Klick på val i väljer och stänger dropdown
- I dropdown enkel finns möjlighet att rensa valt alternativ
- Readonly visar det valda alternativet i fulltext

### Specifika krav för dropdown multi:
- Klick på alternativ väljer och markerar checkbox och stänger inte dropdown
- Valt alternativ är bold och checkbox är markerad
- När dropdown multi är stängd och flera alternativ är valda ska X visas "x st valda", "namn, namn..." eller "Alla valda"
  - Vid många och långa namn bryts text med ... i stängd dropdown
- Klick på "Välj alla" väljer samtliga alternativ och stänger inte dropdown
- På hover visas tooltip som listar hela strängen med valda alternativ separerade med komma
- Readonly visar alla valda alternativ i fulltext i en punktlista(De valda alternativen visas separerade med kommatecken mellanslag ", ")

## Tillgänglighetskrav
- 




