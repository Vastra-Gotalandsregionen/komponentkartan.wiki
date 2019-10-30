# Användningsområde
Filter tag kan vara bra att använda i de fall det finns många sökkriterier. Det finns då möjlighet att dölja sökkriterierna och istället visa filtertaggar. 

## Acceptanskriterier
* Filtertaggar ökar längd dynamiskt beroende på längd på filtret. 
* Texten är i vit brödtext, alltså 16 pt i lilla formatet och 18 pt i stora.
* Texten börjar 10 px in på taggen och har minst 10 px i marginal till strecket på höger sida. För stora storleken ändras detta till 20 px. 
* Höjden på en tag är 25 px i det lilla formatet och 28 px i det stora.
* Krysset är 2 px breda linjer och strecket 1 px. I stora är strecket 17 px högt och i det lilla är det 15 px.
* Taggen är i primär färg enligt komponentkartan och har 1 px rundning. I aktivt läge är skuggan X:0, Y:1, Blur:3 och spread:0. Färg RGBA: 0 0 0 20
* Vid hover ökas skuggan till RGBA: 0 0 0 40
* Pressed state:  taggen minskas med 1 px runt hela. Försvinner på key up.
* Filtertaggen försvinner på mouse up/key up med en liten delay
* Disabled: Bakgrunden blir i inaktiv färg: #87939F
* Fokus på en tag visas med en 3 px blå ram


_Tillgänglighetskrav_

När en filtertag är i fokus:
* Man ska kunna använda tangentbordet för att kunna klicka på filtertaggen.
* Space: aktiverar filter tag (tar bort det filtret)
* Enter: aktiverar filter tag (tar bort det filtret)
* Man ska kunna via tangentbordet navigera sig till filtertaggen i båda enabled och disabled tillstånd. Detta görs med hjälp av piltangenterna ner och höger navigerar till nästa filter & upp och vänster till föregående filter.
* När filter tag försvinner ska fokus flyttas till nästa filter.
* Man ska via en readspeaker höra tillståndet på filtertaggen och vad det står på den. Testa mot Chromevox
* Tabstop på gruppen, se beskrivning för radiogroup i komponentkartan
*  Knappen har rollen ”Button”
* Knappen har en accessible label (för readspeaker). Som standard beräknas det tillgängliga namnet från vilket textinnehåll som helst inom knappelementet aria-label. Tex “Ta bort filtrering Öppen vård”
* När den åtgärd som är associerad med en knapp inte är tillgänglig, har knappen aria-disabled inställd till true.
* Om en knapp är disabled ska det gå att fokusera på den.
