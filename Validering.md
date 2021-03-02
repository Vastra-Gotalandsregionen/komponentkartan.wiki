# Validering

Validering används för fält eller grupper av interaktiva element där systemet förväntar sig någon inmatning eller ställer krav på formatet av det som matas in. Ett enkel exempel är ett namnfält som är obligatoriskt eller ett fält för email adress som förväntar sig innehålla “.” och “@”.

Där det är möjligt bör man implementera inline validering så att meddelandet visas direkt efter användaren har lämnat fältet. Detta kan förstås vara olämplig om fältet t. ex söker i ett extern databas. Då borde det räcka med att validera vid anrop.

Placering av meddelandet bör vara under fältet där valideringsfel uppstår.

![Validering placering](https://user-images.githubusercontent.com/45225935/109646107-09ff5900-7b58-11eb-85b5-1fba36343146.png)<br>

Meddelandet bör vara vägledande och så kort som möjligt. Förslag till text för vanliga valideringsfel som kan uppstå:
- “Obligatoriskt” - tomma fält som måste fyllas i
- “Endast siffror” - där systemet förväntar sig endast siffror
- “[antal] siffror” - då fältet förväntar sig ett bestämt antal siffror 

Undvik där möjligt vaga formuleringar till texten som exempel nedan.

![vag feltext](https://user-images.githubusercontent.com/45225935/109646202-2ef3cc00-7b58-11eb-95b6-47716b01f635.png)

# Kravspecifikation
- Ramen är 1px och färgen är #E83F3F. 
- Valideringsramen följer storleken på respektiv komponent både innan och efter brytgräns.
- Validering ska alltid vara kopplad till ett synligt felmeddelande
- Validering bör användas endast på aktiva element

# Tillgänglighetskrav 
- Vid in-line validering ska felmeddelandet läsas upp av skärmläsare vid byte av fokus.
- Vid asynchronous validering (tex ett fält kopplad till externa system) bör felmeddelandet läsas upp “on submit”. 


