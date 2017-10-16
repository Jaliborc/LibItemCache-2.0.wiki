LibItemCache is a library that allows you to query for inventory information of players and guilds, while keeping you abstracted from the source of the information. Internally, it checks whether the information should be queried from the server and, if not, it will search for compatible caches and request them the information.

* To learn how to use the library, see the [API](API) page.
* To learn how to expose your own cache to the library, see [Interface Protocol](Interface-Protocol).