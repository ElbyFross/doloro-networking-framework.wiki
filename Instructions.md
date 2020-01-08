# Remarks
An instructions using into the `RoutingTable` instances for devine routing behavior and store some metadata.

## Query patterns
As was noted before instruction allows to configure a handling query by a query pattern that allows to describe necessary parts of the query and its value.

The following tables contains allowed query pattern formats. The `part` is a `QueryPart` key from a handling `Query`.

|Sequence | Description | Example |
|:---: | :---: | :---: |
| `!part` | Not allows existing of the `part` into a routing query. | `!USER` |
| `$part` **or** `part`| The `part` is must be included into a query. | `$USER` **or** `USER` |
| `part,part` | The `,` symbol allows add next pattern part | `USER,LOGIN,PASSWORD` |
| `part=value`| **NOT IMPLEMENTED YET** | `ID=100`|

# Overview
## Instruction
The base struct that implements the common API for instruction management. Any other instruction inherits from that `Type`

## PartialAuthorizedInstruction
Provides a data and an API required for connections that demand partical authorization rights (guest rights) on a server.

* Located at the `PipesProvider.Networking.Routing` namespace.
* Implemented by the **DNFCore** lib.
* Derived from the `Instruction`.
* Handles `GET GUEST TOKEN` query processor for receiving the guest token required for transmission lines started with the instruction.

## AuthorizedInstruction
Provides a data and an API required for connection that requires authorization as an **Authority Controller** user.

* Located at the `PipesProvider.Networking.Routing` namespace.
* Implemented by the **Autthority Controller** addon.
* Derived from the `PartialAuthorizedInstruction`.
* Handles `USER LOGON` query processor for receiving the full authorized token required for transmission lines started with the instruction.

# Examples
## Filtering
The following example demonstrates how to create a different routes for groups of queries. Theres considered an abstract situation when you have a `SessionProvider` that manages users' sessions and some different server that contains some content. 

## Exceptions
The following example shows how to exclude some group of queries from the routing.

## Tunnel routing
The following example provides a tables configured to an abstract network architecture where we have a `QueryServer` that receives all queries an then redirect in to some anonymous server.

# Links
#### Related pages
* [RoutingTable](https://github.com/ElbyFross/doloro-networking-framework/wiki/RoutingTable)
* [SessionProvider](https://github.com/ElbyFross/doloro-networking-framework/wiki/SessionProvider)
* [USER LOGON](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-LOGON)
* [GET GUEST TOKEN](https://github.com/ElbyFross/doloro-networking-framework/wiki/GET-GUEST-TOKEN)

