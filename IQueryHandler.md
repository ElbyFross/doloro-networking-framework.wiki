# Remarks
An interface that defines the base API required for handling queries by server apps developed with a **DNF**.

* All classes wwhose implement that interface will auto detected by `UniformQueries.API` during first call and will be looked during calls `UniformQueries.API.TryFindQueryHandler` method that looks for handler suitable for certain query's pattern defined at the `IQueryHandler.IsTaget` method of an each handler.

# Examples
The **DNF** has a bunch of implemented query handlers. 
#### Authority controller addon
* [USER NEW](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-NEW) 
* [USER LOGON](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-LOGON)
* [USER LOGOFF](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-LOGOFF) 
* [USER BAN](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-BAN)
* [USER UPDATE PASSWORD](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-UPDATE-PASSWORD)
* [SET TOKEN RIGHTS](https://github.com/ElbyFross/doloro-networking-framework/wiki/SET-TOKEN-RIGHTS)

#### Core
* [GET GUEST TOKEN](https://github.com/ElbyFross/doloro-networking-framework/wiki/GET-GUEST-TOKEN)
* [GET PUBLIC KEY](https://github.com/ElbyFross/doloro-networking-framework/wiki/GET-PUBLIC-KEY)