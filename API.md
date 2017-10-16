Working with LibItemCache's API is very similar to working with Blizzard's: for example, the method  `:GetItemInfo(owner, bag, slot)` works much alike the server method `GetItemInfo(bag, slot)`.

It is strictly better than using Blizzard's API though, because it allows you to select the [owner](Data-Specification#ownerID) to query, and works independently of your character's location - for instance, whether he/she is at the bank is irrelevant.


## Query API
#### `:GetOwnerInfo(owner)`
#### `:GetBagInfo(owner, bag)`
#### `:GetItemInfo(owner, bag, slot)`
#### `:IterateOwners()`