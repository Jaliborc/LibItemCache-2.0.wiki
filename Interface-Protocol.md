If your addon stores character or guild item data, it can share it through LibItemCache. This is done by declaring an _interface_, which is a [LibStub](https://www.wowace.com/projects/libstub) library that implements a couple of methods. The advantage of this approach is that your addon won't need to include LibItemCache nor to be aware of it.

Here is a simple example of an interface:
````lua
local interface = LibStub:NewLibrary('MyItemCacheInterface', 1)
interface.IsItemCache = true

function interface:GetGuildItem(realm, guild, tab, slot)
    return {id = 6948} -- always return an hearthstone
end 
````

:bulb: An _interface_ does not need to implement all of the protocol methods. LibItemCache will seamlessly use any number of methods you declare, and look for other implementations in other interfaces of the ones you do not.

:warning: The field `IsItemCache` needs to be set to true. This will inform LibItemCache to search this library for the protocol methods.

# Player Methods
The following is a list of the methods that LibItemCache will use if found in an interface to retrieve player data.

#### `:GetPlayer(realm, player)`
Takes in a realm name and the name of a character. Must return an [owner data structure](Data-Specification#owner-data) or nil. The structure does not need to declare all the fields as LibItemCache will  complete fields, such as `cached` or `isguild`, as best as it can.

#### `:GetBag(realm, player, bagID)`
Takes in a realm name, the name of a character and a [bag slot ID](https://wow.gamepedia.com/BagId). Must return a [bag data structure](Data-Specification#bag-data) or nil. In the case of customizable container slots, the field `link` can be nil, an incomplete [hyperlink](https://wow.gamepedia.com/ItemLink) or even an incomplete [item string](https://wow.gamepedia.com/ItemString). LibItemCache will then use either the `link` or `id` fields to reconstruct information about the container item.

#### `:GetItem(realm, player, bag, slot)`
Takes in a realm name, the name of a character, a [bag slot ID](https://wow.gamepedia.com/BagId) and the item slot number. Must return an [item data structure](Data-Specification#item-data) or nil. Just as above, information can be reconstructed from an incomplete `link`.

#### `:GetEquipment(realm, player, slot)`
Just as `:GetItem`, but expects [item data](Data-Specification#item-data) regarding a character's equipment slot.

#### `:GetVoidItem(realm, player, slot)`
Just as `:GetItem`, but expects [item data](Data-Specification#item-data) regarding a character's void storage.

#### `:GetPlayers(realm)`
Takes in a realm name. Must return a [stateless iterator](https://www.lua.org/pil/7.3.html) over the playable characters in that realm or nil.

# Guilds Methods
The protocol for guilds mirrors very closely the one for players described above.

#### `:GetGuild(realm, name)`
Same as `:GetPlayer`, but takes in a guild name instead one of a player.

#### `:GetGuildTab(realm, guild, tabID)`
Same as `:GetBag`, but takes in a guild name and a guild tab ID instead of of a character name and a bag ID. Expects [bag data](Data-Specification#bag-data) regarding the guild bank tab.

#### `:GetGuildItem(realm, guild, tab, slot)`
Same as `:GetItem`, but takes in a guild name and a guild tab ID instead of of a character name and a bag ID. Expects [item data](Data-Specification#item-data) regarding the guild bank item slot.

#### `:GetGuilds(realm)`
Takes in a realm name. Must return a [stateless iterator](https://www.lua.org/pil/7.3.html) over the known guilds in that realm or nil.