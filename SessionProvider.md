# Remarks
The server provided by the **DNF** as ready to use solution. The second purpose of that development is providing an example of a product developed with the framework.

## Purposes
Handles queries of the **AuthorityController`** addod that implements a user impersonation system into the servers ecosystem. 
* Controls users's rights and features access. 
* Handles authority session features. 

## How it work
The following list describes an order of actions fulfillment by the server from the start.

1. Checks a conflict with other started instances and prevent it.
2. Loads assemblies from the `APP_FOLDER\libs\` directory.
3. Rescans loaded assemblies by the [TypeRelacer](https://github.com/ElbyFross/uniform-data-operator/wiki/TypeRaplacer).
4. Starts queries' monitor server handlers with a `dnfAUTH` pipes for receiving clients' queries.
5. Starts a `guest` pipe that will broadcast guest tokens.
6. Main thread starts waiting for users commands.

# Links
### Projects
* [Source](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Examples/Servers/SessionProvider/Server.cs)

### Related pages
* [TypeRelacer](https://github.com/ElbyFross/uniform-data-operator/wiki/TypeRaplacer)
* [RelayServer](https://github.com/ElbyFross/doloro-networking-framework/wiki/RelayServer)
* [General security](https://github.com/ElbyFross/doloro-networking-framework/wiki/General-security)