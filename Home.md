## The problem
It's common for _World of Warcraft addons_ to require information of the items the player possesses, wether it is from the inventory, bank, vault, or even from other characters he owns. The problem is that, to be able to access such information, you can't rely on the server, as it only provides it on certain conditions.

The solution sounds simple: _addons_ much cache the information when it is available for later use. But, as addons can't share recorded databases, each add-on must implement its own caching system, or to require the installation  of an already existent one.

Both of them have flaws. For the first, users may end up having several copies of the same data running on their RAM (bad, but not awful) and each developer must code and maintain his own system (OH NO!). For the second, users must download the required dependency separately (hey, users don't have time for that!).

## The solution
LibItemCache provides a simple solution: it handles all the access to information for the developer. When the data is available from the server, it retrieves it that way. When not, it retrieves it from a caching system. Support for other caching systems is easy and simple to implement.

![LibItemCache explained](https://github.com/Jaliborc/LibItemCache-1.0/wiki/Graph.png)

_* Account thieves usually return no information, as they empty banks, vaults and inventories._

## An API on steroids

## Why should I use it?

## Supporting other caches