Kind of an enchantment system overhaul.
### Bookshelf Detection
Bookshelves and filled chiseled bookshelves may be used to increase enchantment level.  
Bookshelves and chiseled bookshelves (filled or not) do not impede detection of other bookshelves, so you can have a big block of bookshelf or aisles or whatever you want, for example:  
<img width="844" height="578" alt="image" src="https://github.com/user-attachments/assets/fa662787-c5bb-4e31-8983-38b3efab12d3" />  
You can see some enchantment particles coming from bookshelves in the second aisle. They are indeed counting towards the enchantment level.

The detection area is a 9x9x9 cube centered on the enchanting table. However, the 3x3x9 column in the middle of that cube is an area where bookshelves cannot be detected.  
<img width="479" height="464" alt="image" src="https://github.com/user-attachments/assets/45f1f263-d5f9-4675-b7ab-c2c96111413c" />  
Bookshelves can be placed in the red column and not impede detection of other bookshelves. The bookshelves in the column just won't count towards enchantment level. 

### Enchantment Filtering
Filled chiseled bookshelves with enchanted books will filter available enchantments to the enchantments found in those enchanted books.  
Here I have put an efficiency book and a fortune book in a chiseled bookshelf, which means I will only get those enchantments when enchanting tools.  
<img width="854" height="480" alt="2026-05-31_21 12 19" src="https://github.com/user-attachments/assets/2436495e-a635-4791-bb1e-4b0c1fb856ce" />  
<img width="854" height="480" alt="2026-05-31_21 12 35" src="https://github.com/user-attachments/assets/c2a85bfe-7fca-4722-9d0d-241b0e8767fc" />  

Consequently this will mean no other enchantments will be available. Trying to enchant armor yields no possible enchantments:  
<img width="854" height="480" alt="2026-05-31_21 14 36" src="https://github.com/user-attachments/assets/f0deb6bf-e36e-425b-8c42-12e20f27f593" />  

We can just slap this in a chiseled bookshelf (multiple enchantments on one book do work):  
<img width="227" height="92" alt="image" src="https://github.com/user-attachments/assets/933475bd-7c08-420c-8f54-b0c43b66b38d" />  
And we get this:  
<img width="854" height="480" alt="2026-05-31_21 18 51" src="https://github.com/user-attachments/assets/cefc571e-7ae5-48b9-8a05-aecaa6da94af" />  
<img width="854" height="480" alt="2026-05-31_21 19 11" src="https://github.com/user-attachments/assets/759d48ff-3b84-472b-b699-f9d06dba90af" />

### Enchantment Selection
This mod also changes the way enchantments are selected. In vanilla, once an enchantment is applied it is removed from the pool of enchantments to select from in the next random enchantment. This behavior has been removed. The enchantment weights have also been changed to be equal for all enchantments that are possibly applicable to the item. They all have an equal chance of being selected for each roll, and incompatible enchants are not removed from the pool but still are not applied if selected. 

Once you bring enchantment filtering into the mix however, enchantment weights are determined by the summed power level of enchantments in the chiseled bookshelves, giving you granular control over enchantment selection chance. For example, a Protection IV book and a Blast Protection I book will result in a 4/5 chance to get Protection, and a 1/5 chance to get Blast Protection. Adding another instance of Protection IV in the chiseled bookshelves would turn those odds into 8/9 and 1/9.

### Max Enchantment Powers

| Enchantment           | Max Power (Casual) | Max Power (Pro) |
| --------------------- | ------------------ | --------------- |
| Aqua Affinity         | II                 | III             |
| Bane of Arthropods    | VII                | X               |
| Blast Protection      | VII                | VIII            |
| Breach                | VI                 | VIII            |
| Channeling            | Unchanged          | Unchanged       |
| Curse of Binding      | Unchanged          | Unchanged       |
| Curse of Vanishing    | Unchanged          | Unchanged       |
| Density               | VII                | X               |
| Depth Strider         | V                  | VI              |
| Efficiency            | VII                | X               |
| Feather Falling       | VII                | VIII            |
| Fire Aspect           | III                | IV              |
| Fire Protection       | VII                | VIII            |
| Flame                 | Unchanged          | Unchanged       |
| Fortune               | V                  | VI              |
| Frost Walker          | V                  | IV              |
| Impaling              | VII                | X               |
| Infinity              | Unchanged          | Unchanged       |
| Knockback             | V                  | IV              |
| Looting               | V                  | VI              |
| Loyalty               | V                  | VI              |
| Luck of the Sea       | V                  | VI              |
| Lunge                 | V                  | VI              |
| Lure                  | V                  | VI              |
| Mending               | Unchanged          | Unchanged       |
| Multishot             | III                | III             |
| Piercing              | VII                | VIII            |
| Power                 | VII                | X               |
| Projectile Protection | VII                | VIII            |
| Protection            | VII                | VIII            |
| Punch                 | V                  | IV              |
| Quick Charge          | V                  | VI              |
| Respiration           | V                  | VI              |
| Riptide               | V                  | VI              |
| Sharpness             | VII                | X               |
| Silk Touch            | Unchanged          | Unchanged       |
| Smite                 | VII                | X               |
| Soul Speed            | V                  | VI              |
| Sweeping Edge‌         | V                  | VI              |
| Swift Sneak           | V                  | VI              |
| Thorns                | V                  | VI              |
| Unbreaking            | V                  | VI              |
| Wind Burst            | V                  | VI              |

