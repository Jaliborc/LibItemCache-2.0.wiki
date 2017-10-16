Working with LibItemCache's API is very similar to working with Blizzard's: for example, the method  `:GetItemInfo(owner, bag, slot)` works much alike the server method `GetItemInfo(bag, slot)`.

It is strictly better than using Blizzard's API though, because it allows you to select the _owner_ to query, and works independently of your character's location - for instance, whether he/she is at the bank is irrelevant.

## Query API
#### `:GetOwnerInfo(ownerID)`
Returns [information](Data-Specification#OwnerData) about the requested _owner_, such as class, gender and money owned, given a valid [ownerID](Data-Specification#ownerID). An _owner_ is an in-game entity that possesses items - currently, a character or a guild.

````
local info = LibStub('LibItemCache-2.0'):GetOwnerInfo('Smartypants')
print(info.money)
````

:bulb: All LibItemCache functions assume that, if [ownerID](Data-Specification#ownerID) is nil, then the current character being played is the _owner_ being queried.

#### `:GetBagInfo(ownerID, bagID)`
#### `:GetItemInfo(ownerID, bagID, slot)`
#### `:IterateOwners()`