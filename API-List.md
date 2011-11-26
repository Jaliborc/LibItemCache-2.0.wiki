**The _player_ argument always defaults to the current player if not provided.**

## :GetItemInfo(player, bag, slot)
* works alike [GetItemInfo](http://www.wowpedia.org/API_GetItemInfo). If _bag_ is set to "vault", works alike `GetVoidItemInfo`
* in both case, return an extra final argument _isCached_, which is true when the information does not come from the server

## :GetBagInfo(player, bag)
* returns itemLink, count, icon, equipSlot, size, isCached
* _isCached_ is true when the information does not come from the server

## :GetBagType(player, bag)
* returns isCached, isBank, isVault

## :IteratePlayers()
* allows

## :GetPlayerInfo(player)