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
This mod also changes the way enchantments are selected. It may be beneficial understand the vanilla behavior, which you can read about This is vanilla behavior and you can find out more at [here.](https://minecraft.wiki/w/Enchanting_table_mechanics#How_enchantments_are_chosen). In vanilla, once an enchantment is applied it is removed from the pool of enchantments to select from in the next random enchantment. This behavior has been removed in this mod. The enchantment weights have also been changed to be equal for all enchantments that are possibly applicable to the item. They all have an equal chance of being selected for each roll, and incompatible enchants are not removed from the pool but still are not applied if selected. 

Once you bring enchantment filtering into the mix however, enchantment weights are determined by the summed power level of enchantments in the chiseled bookshelves, giving you granular control over enchantment selection chance. For example, a Protection IV book and a Blast Protection I book will result in a 4/5 chance to get Protection, and a 1/5 chance to get Blast Protection. Adding another instance of Protection IV in the chiseled bookshelves would turn those odds into 8/9 and 1/9.

### Max Enchantment Levels  
In casual mode, the max enchantment level is 50, with each bookshelf adding 1 enchantment level. In pro mode, the max is 1000, with each bookshelf adding 2 levels. 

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

### Enchantment Availability
There are min costs to enchantments that determine at what point enchantments are available. The way this is calculated takes factors like tool enchantability and available enchantment level into account, but also has some element of randomness to it. The table below shows the minimum modified enchantment levels (before those calculations take place) as defined in the mod. The effect of those calculations using the below values is that you will see these enchantments start to show up _around_ these enchantment levels (that green number influenced by the number of bookshelves).  

Enchantment filtering also honors this, so if you filter out for example all enchantments except for mending, you must have enough bookshelves still in order to generate that enchantment.  
| Enchantment           | Min Modified Enchantment Cost (Casual) | Min Modified Enchantment Cost (Pro) |
|-----------------------|----------------------------------------|-------------------------------------|
| Aqua Affinity         | 1                                      | 1                                   |
| Bane of Arthropods    | 5                                      | 5                                   |
| Blast Protection      | 5                                      | 5                                   |
| Breach                | 5                                      | 15                                  |
| Channeling            | 25                                     | 256                                 |
| Curse of Binding      | 50                                     | 512                                 |
| Curse of Vanishing    | 50                                     | 512                                 |
| Density               | 5                                      | 5                                   |
| Depth Strider         | 5                                      | 10                                  |
| Efficiency            | 1                                      | 1                                   |
| Feather Falling       | 5                                      | 5                                   |
| Fire Aspect           | 5                                      | 10                                  |
| Fire Protection       | 5                                      | 10                                  |
| Flame                 | 20                                     | 250                                 |
| Fortune               | 5                                      | 15                                  |
| Frost Walker          | 43                                     | 512                                 |
| Impaling              | 1                                      | 1                                   |
| Infinity              | 20                                     | 250                                 |
| Knockback             | 5                                      | 5                                   |
| Looting               | 5                                      | 15                                  |
| Loyalty               | 5                                      | 12                                  |
| Luck of the Sea       | 5                                      | 15                                  |
| Lunge                 | 5                                      | 5                                   |
| Lure                  | 5                                      | 15                                  |
| Mending               | 55                                     | 512                                 |
| Multishot             | 5                                      | 20                                  |
| Piercing              | 1                                      | 1                                   |
| Power                 | 1                                      | 1                                   |
| Projectile Protection | 5                                      | 3                                   |
| Protection            | 1                                      | 1                                   |
| Punch                 | 5                                      | 12                                  |
| Quick Charge          | 5                                      | 12                                  |
| Respiration           | 5                                      | 10                                  |
| Riptide               | 5                                      | 17                                  |
| Sharpness             | 1                                      | 1                                   |
| Silk Touch            | 15                                     | 256                                 |
| Smite                 | 5                                      | 5                                   |
| Soul Speed            | 43                                     | 512                                 |
| Sweeping Edge         | 5                                      | 5                                   |
| Swift Sneak           | 43                                     | 512                                 |
| Thorns                | 5                                      | 10                                  |
| Unbreaking            | 5                                      | 5                                   |
| Wind Burst            | 43                                     | 512                                 |
