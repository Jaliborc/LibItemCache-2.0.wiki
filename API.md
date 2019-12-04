Working with LibItemCache's API is very similar to working with Blizzard's: for example, the method  `:GetItemInfo(owner, bag, slot)` works much alike the server method `GetItemInfo(bag, slot)`.

It is strictly better than using Blizzard's API though, because it allows you to select the _owner_ to query, and works independently of your character's location - for instance, whether he/she is at the bank is irrelevant.

# Query API
#### `:GetOwnerInfo(ownerID)`
Returns [information](Data-Specification#owner-data) about the requested _owner_, such as class, gender and money owned, given a valid [ownerID](Data-Specification#ownerid). An _owner_ is an in-game entity that possesses items - currently, a character or a guild.

````lua
local info = LibStub('LibItemCache-2.0'):GetOwnerInfo('Smartypants')
print(info.money)
````

:bulb: All LibItemCache functions assume that, if [ownerID](Data-Specification#ownerid) is nil, then the current character being played is the _owner_ being queried.

#### `:GetBagInfo(ownerID, bagID)`
Returns an information [data structure](Data-Specification#bag-data) about the requested bag. Note that the Void Storage is considered a bag as well, and that guild bank tabs are considered bags owned by the guild. See more in [bagID](Data-Specification#bagid).

````lua
local info = LibStub('LibItemCache-2.0'):GetOwnerInfo('Smartypants', 1)
print(info.icon, info.free)
````

#### `:GetItemInfo(ownerID, bagID, slot)`
Similarly to `:GetBagInfo`, returns an information [data structure](Data-Specification#item-data) about the requested item slot.

# Listing API
#### `:IterateOwners()`
Returns a [stateless iterator](https://www.lua.org/pil/7.3.html) over all the cached onwers (players and guilds) that belong to the current realm being played on, or to realms the current one is connected to.

````lua
for ownerID in LibStub('LibItemCache-2.0'):IterateOwners() do
  print(ownerID)
end
````

# Location API
:warning: Section is currently not documented.

# Static API
:warning: Section is currently not documented.