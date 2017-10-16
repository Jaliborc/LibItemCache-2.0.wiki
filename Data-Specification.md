# Identifiers
### ownerID


### bagID
The bagID identifies a single item container that contains multiple item slots. The possible values for bagID change depending on the owner type. For a guild, the only possibility is:
* `1` to `5` for the guild bank tabs

Meanwhile, for a character, the current possibilities are:
* `-2` for the reagent bank
* `-1` for the main bank bag
* `0` for the backpack
* `1` to `4` for the bags on the character
* `5` to `11` for the custom bank bags
* `'equip'` for the character's equipment
* `'vault'` for the void storage

:warning: Note that both tabs of the void storage are considered a single bag of 180 slots.



# Data Structures
### Item Data
### Bag Data
### Owner Data