Här kommer det beskrivas vilka element som finns på varje sida och hur de förhåller sig till varandra.

# Ingående delar

Alla sidor består av:
* En `vgr-header` som innehåller logotypen och vilken användare som är inloggad. Det finns möjlighet att ha en `vgr-header-menu` för t.ex. länkar och profilhantering.
* En `vgr-menu` till vänster som kan delas upp i sektioner samt med möjlighet att gruppera olika menyval. 
* `vgr-page-header` är ett element för att visa sidans titel och för att gruppera kontroller som ska alltid ska vara synliga på sidan, eftersom page-headern är sticky. Det är valfritt att ha en page-header på sidan. 
* `vgr-page-block` är en behållare där majoriteten av sidans innehåll finns i. Man kan ha ett eller flera block per sida och de kan antingen vara vita eller transparenta. Det är möjligt att göra page-blocks sticky. 
* `vgr-action-panel` är behållare för innehåll som öppnas för att visas temporärt, t.ex. formulär. Notera att det även kan vara lämpligt att lägga formulär i andra komponenter, så som `vgr-grid` där 

När sidan växer under fold (alltså det finns mer innehåll än vad som kan visas på skärmen) dyker en knapp upp för att ta användaren tillbaka till toppen på sidan. 
Layouten utgår från att allt huvudinnehåll placeras i mitten och att innehållet växter nedåt. Utgångspunkt för layouten är dels att de system som komponentkartan är sprunget ur har en liknande layout. Maxbredd för content är vald utifrån andra myndigheters sidor som anses vara en god norm. Layouten ger även goda möjligheter att anpassa till mindre storlekar och gå mot en mobil användning. 

### Att utreda
* Bör huvudmenyn kunna döljas eller kollapsas?

