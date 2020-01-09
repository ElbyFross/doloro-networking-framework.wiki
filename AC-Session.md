# Remarks
`Session` is one of the most important entities of the Authority Controller addon. An instance of that class impersonates a current authority session and manages all generated tokens and its rights.

* The class located at the `AuthorityController` namespace.
* Implements **Singleton** pattern. A current instance available via the `AuthorityController.Session.Current` property.
* Allows a multi-layer network architecture where existed following servers that must be informed about allocated tokens and provided rights.

# Examples
## Assigning of a new token
The following example demonstrates the way to assign a token to some `User`.

#### C#
```
```

## Getting token info
The follwong example shows how to get an information about a token.

#### C#
```
```

## Closing a session for token
In that example we will finalize the token rights and close it's session.

#### C#
```
```

# Links
## Realted pages
#### Queries:
* [USER LOGON](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-LOGON) 
* [USER LOGOFF](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-LOGOFF) 
* [SET TOKEN RIGHTS](https://github.com/ElbyFross/doloro-networking-framework/wiki/SET-TOKEN-RIGHTS)
* [GET GUEST TOKEN](https://github.com/ElbyFross/doloro-networking-framework/wiki/GET-GUEST-TOKEN) 
#### Articles:
* [Routing tables](https://github.com/ElbyFross/doloro-networking-framework/wiki/RoutingTable)