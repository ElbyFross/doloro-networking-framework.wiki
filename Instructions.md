# Remarks
A struct that contains an instruction about target adress by relative query params.

## Query patterns
As was noted before instruction allows to configure a handling query by a query pattern that allows to describe necessary parts of the query and its value.

The following tables contains allowed query pattern formats. The `part` is a `QueryPart` key from a handling `Query`.

|Sequence | Description | Example |
|:---: | :---: | :---: |
| `!part` | Not allows existing of the `part` into a routing query. | `!USER` |
| `$part` **or** `part`| The `part` is must be included into a query. | `$USER` **or** `USER` |
| `part,part` | The `,` symbol allows add next pattern part | `user,login,password` |
| `part=value`| **NOT IMPLEMENTED YET** | `id=100`|

# Overview
## Instruction

## PartialAuthorizedInstruction
Provides a data and an API required for connections that demand partical authorization rights on a server.

## AuthorizedInstruction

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

