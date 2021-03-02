# Validering

Validering används för fält eller grupper av interaktiva element där systemet förväntar sig någon inmatning eller ställer krav på formatet av det som matas in. Ett enkel exempel är ett namnfält som är obligatoriskt eller ett fält för email adress som förväntar sig innehålla “.” och “@”.

Där det är möjligt bör man implementera inline validering så att meddelandet visas direkt efter användaren har lämnat fältet. Detta kan förstås vara olämplig om fältet t. ex söker i ett extern databas. Då borde det räcka med att validera vid anrop.

