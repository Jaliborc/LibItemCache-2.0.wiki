LibItemCache establishes a few data types that are central to the library's functionality - identifiers for entities and containers, and data structures for function returns. This page describes all of them.

# Identifiers
### ownerID
When designing LibItemCache, a major goal was to make owners easily identifiable with a single variable, while making sure that variable is human readable.

As such, owners are identified with ID strings, which are composed by the conjugation of their name and the realm they reside on. For example, the character _Lazypants_ from _Shattered Halls_ would be identified as `'Lazypants - Shattered Halls'`. Yet, nothing prevents a guild from having the same name as a character on the same realm. As such, guilds are identified by a registered trademark symbol before their name. For example, guild _Noobs_ from that same server would be identified as `'® Noobs - Shattered Halls'`.

If the realm portion of the ID is omitted, the library assumes you meant the current realm the player is logged on.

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