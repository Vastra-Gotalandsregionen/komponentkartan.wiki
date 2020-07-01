Ikonerna som används i Komponentkartan kommer från [Font Awesome](https://fontawesome.com/icons?d=gallery) och den som använder sig av designsystemet kan anropa alla ikoner som är gratis.  

# Att använda ikoner
Ikoner bör användas i kombination med text i första hand, då ikoner kan vara svåra att tolka när de står själva. De bör alltså användas för att förstärka ett budskap snarare än att förmedla det.

I vissa fall är det lämpligt att använda ikonen självstående, t.ex. för att förmedla en status såsom “granskad” eller “godkänd”. Det är rekommenderat att använda tooltip för att förtydliga vad ikonen betyder.

Ikoner som förmedlar information behöver ha en hög kontrast mot sin bakgrund för att kunna läsas av användare som tittar på skärmen. Därför är det endast tillåtet att använda de primära färgerna i färgkartan på ikonerna. Undantaget är när ikonen ska reflektera ett inaktivt läge, då är det tillåtet att ha en lägre kontrast. Färgerna som är tillåtna begränsas av komponenten. <br>

*Exempel på ikoner:* <br>

![icons](https://user-images.githubusercontent.com/35460884/86257039-4dfd2100-bbb9-11ea-9e4f-bfc90c1b5c8d.png) <br>

## Tillgänglighet
När ikonen används för att förstärka en text behöver skärmläsaren inte läsa upp ikonen, eftersom den är redundant. I de fall då ikonen används själv behöver aria-label sättas för att skärmläsaren ska kunna läsa upp den.

Enligt WCAG 2.1 ska icke-textelement ha en hög kontrast mot sin bakgrund så att personer med nedsatt syn kan läsa och tolka dem. För att uppnå detta kriterie ska ikonerna endast ha färger med god kontrast mot bakgrunden. I Komponentkartans färgkarta är dessa färger de primära färgerna, success, fail och textfärgen.

Mer information om kontrast finns på: https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html

## Hur olika ikoner används (inte klar!)
Här planerar vi att beskriva vilka ikoner vi brukar använda i Komponentkartan och vad de då symboliserar. T.ex. använder vi en symbol av ett gem för att visa att en fil är kopplad till något. 