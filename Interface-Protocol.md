If your addon stores character or guild item data, it can share it through LibItemCache. This is done by declaring an _interface_, which is a [LibStub](https://www.wowace.com/projects/libstub) library that implements a couple of methods. The advantage of this approach is that your addon won't need to include LibItemCache nor to be aware of it.

Here is a simple example of an interface:
````
local interface = LibStub:NewLibrary('MyItemCacheInterface', 1)
interface.IsItemCache = true

function interface:GetGuildItem(realm, guild, tab, slot)
    return {id = 6948} -- always return an hearthstone
end 
````
:warning: The field `IsItemCache` needs to be set to true. This will inform LibItemCache to search this library for the protocol methods.

# Protocol Methods

