# Key points
Purposes of a server app can be different and not set in stone. The **DNF** provides a several server implementations for covering base purposes.

* The server in the **DNF** ecosystem is not a physical machine. It's just a thread that implements a server loop logic.
* The normal case when your server instance has a sub-servers. **Example:** The server can has broadcast sub-server that shares guest tokens to connected clients. The same server can has a few sub-servers that implements a several lines for handling queries.
* The server must be derived from the [BaseServer](https://github.com/ElbyFross/doloro-networking-framework/wiki/BaseServer) or from inherited one.

# API overview
| Method | Description |
| :---: | --- |
| `SendAnswerViaPP` | Sends an answer to a client by using a query metadata to build a backward path. Using a `NamedPipe` for transmission.
| `pipeName` | A name of the pipe that will be started int the default server loop implemented by the [ServerAPI](https://github.com/ElbyFross/doloro-networking-framework/wiki/ServerAPI). |
| `securityLevel` | A security policy that will applied to the pipe during establishing a server thread.

# Examples
The **DNF** implements the several in-box servers:
* [QueriesServer](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Examples/Servers/QueriesServer/Server.cs) - the server that handles queries defined using the [IQueryHandler](https://github.com/ElbyFross/doloro-networking-framework/wiki/IQueryHandler).
* [SessionProvider](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Examples/Servers/SessionProvider/Server.cs) - the server from the **AuthorityController** addon that handles users' authority session.
* [RelayServer](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Core/DNFCore/UniformServer/Providers/Standard/RelayServer.cs) - server that relais transmission between client and other server.
* [BroadcastServer](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Core/DNFCore/UniformServer/Providers/Standard/BroadcastingServer.cs) - the server that broadcast some message to an every connected client.

Those code is per step documented and are better example.

# Links
### See also
* [First client app](https://github.com/ElbyFross/doloro-networking-framework/wiki/First-client-app)
* [First server app](https://github.com/ElbyFross/doloro-networking-framework/wiki/First-server-app)