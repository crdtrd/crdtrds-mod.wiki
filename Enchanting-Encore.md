Kind of an enchantment system overhaul.
### Bookshelf Detection
Bookshelves and filled chiseled bookshelves may be used to increase enchantment level.  
Bookshelves and chiseled bookshelves (filled or not) do not impede detection of other bookshelves, so you can have a big block of bookshelf or aisles or whatever you want, for example:  
<img width="844" height="578" alt="image" src="https://github.com/user-attachments/assets/fa662787-c5bb-4e31-8983-38b3efab12d3" />  
You can see some enchantment particles coming from bookshelves in the second aisle. They are indeed counting towards the enchantment level.

The detection area is a 9x9x9 cube centered on the enchanting table. However, the 3x3x9 column in the middle of that cube is an area where bookshelves cannot be detected.  
<img width="479" height="464" alt="image" src="https://github.com/user-attachments/assets/45f1f263-d5f9-4675-b7ab-c2c96111413c" />  
Bookshelves can be placed in the red column and not impede detection of other bookshelves. The bookshelves in the column just won't count towards enchantment level. 