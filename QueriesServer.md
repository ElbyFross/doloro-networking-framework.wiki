# Remarks
The server provided by the **DNF** as ready to use solution. The second purpose of that development is providing an example of a product developed with the framework.

## Purposes
Providing a server that will started at the machine with a **guest LSA policy** that will encapsulate an internal servers ecosystem like: auth providers, data servers, etc. 

* Allows to hide other servers from users to increase security. 
* Allows to reduce `RoutingTable` defined for a client app to an instruction forwards to the single server entity.

## How it work
The following list describes an order of actions fulfillment by the server from the start.

1. Checks a conflict with other started instances and prevent it.
2. Loads assemblies from the `APP_FOLDER\libs\` directory.
3. Rescans loaded assemblies by the [TypeRelacer](https://github.com/ElbyFross/uniform-data-operator/wiki/TypeRaplacer).
4. Sets the **LSA policy** of the device to the [Anonymous](https://github.com/ElbyFross/doloro-networking-framework/wiki/General-security#securitylevel) mode.
5. Loads routing tables from the `APP_FOLDER\plugins\` and the `APP_FOLDER\resources\routing\` folders.
6. Starts a [RelayServer](https://github.com/ElbyFross/doloro-networking-framework/wiki/RelayServer) with the `OPEN_CHANEL` pipes (`THB_QUERY_SERVER` by default).
7. Looks for defined `RelayInstruction` instances with the `Broadcasting` relay behavior and establish a [RelayServer](https://github.com/ElbyFross/doloro-networking-framework/wiki/RelayServer) for each found.
8. Main thread starts waiting for users commands.

# Links
### Projects
* [Source](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Examples/Servers/QueriesServer/Server.cs)

### Related pages
* [TypeRelacer](https://github.com/ElbyFross/uniform-data-operator/wiki/TypeRaplacer)
* [RelayServer](https://github.com/ElbyFross/doloro-networking-framework/wiki/RelayServer)
* [General security](https://github.com/ElbyFross/doloro-networking-framework/wiki/General-security)