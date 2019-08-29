# Användningsområde
VGRdekal* får endast användas på färgerna röd, blå och grön. Länkar i header menu kan gå till sidor inom applikationen samt externa sidor. När header menu länkar ut till externa sidor rekommenderas att en ny flik öppnas i webbläsaren. 

_*VGRdekal är illustrationen på bakgrunden, inte logotypen till vänster._

![headern](https://user-images.githubusercontent.com/33897418/58317063-4f381800-7e15-11e9-8fe4-534ab3bdc84d.jpg)
![headerR](https://user-images.githubusercontent.com/33897418/58317051-4ba49100-7e15-11e9-87b2-91f34143e0f3.jpg)
![headerg](https://user-images.githubusercontent.com/33897418/58317071-55c68f80-7e15-11e9-9fc2-5fa2b5c0ee22.jpg)
![headerb](https://user-images.githubusercontent.com/33897418/58317078-58c18000-7e15-11e9-904d-3c3eddd31218.jpg)

Klickyta för headermeny:<br>
<img width="215" alt="Skärmavbild 2019-05-24 kl  11 21 49" src="https://user-images.githubusercontent.com/33897418/58317500-282e1600-7e16-11e9-9673-ca3384aa4d41.png">

# Kravspecifikation
### Header
* Header har en fast höjd på 80 px.
* Logotyp i v-hörn konfigureras själv inom ramen 50h x 300w px.
* Headers bredd växer och minskar med webbläsaren.
* VGR-dekal är valbar.

### Header menu
* Headermeny är positionerad till höger i headern.
* Headermeny i stängt läge består främst av inloggningsuppgifter.
* Headermeny visar endast två initialer till den person som är inloggad.
* Headermeny har alltid 20 px marginal till högerkant och följer webbläsarens bredd.
* Vid klick på header menu(se klickyta på bild nedan) öppnas header menu.
  * Klickytan växer efter den inloggades namn med 20 px extra till vänster.
  * I de fall den inloggades namn är kortade än "Inloggad som" så går klickytan 20 px extra till vänster om "Inloggad som".
* Headermeny stängs vid val av menyalternativ och klick utanför meny.
* Headermenyn har sex olika tillstånd(se bild nedan):
  * Aktiv
  * Vald
  * Hover
  * Aktiv, vald över annan
  * Fokus
  * Inaktiv
* Text i headermenyn är svart #151515.
* Headermenyn som har undernivåer visas med svart #151515 chevron .
* Markeringen i vänsterkant följer färgens tema.
* Det finns möjlighet att visuellt separera menyn med en linje.
* Det är möjligt att välja färg på initialerna. 
* Det är möjligt att välja färg på bakgrunden till initialerna.

*Tillgänglighetskrav*
* Space och enter öppnar dropdown.
* Pil upp: Fokuserar föregående val i menyn.
* Pil ner: Fokuserar nästa val i menyn.
* Enter: Väljer det fokuserade valet och stänger menyn.
* Space: Väljer det fokuserade valet och stänger menyn.
* Esc: Stänger menyn utan att välja något och fokuserar på menyn.
* Enter:
  * När fokus är på menyval som har undermeny öppnas den och fokus placeras på första menyvalet i undermenyn
* Space:
  * När fokus är på menyval som har undermeny öppnas den och fokus placeras på första menyvalet i undermenyn
* Tab går ur menyn och stänger den utan att välja
* Innehållet går att läsa upp med skärmläsare


