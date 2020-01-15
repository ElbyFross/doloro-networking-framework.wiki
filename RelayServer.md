# Remarks
A ready to use server solution provided in the **Standard** package of the **DoloroNetworkingFramework**.

* Located at the `UniformServer.Standard` namespace.
* Derived from the `BaseServer`.
* Implements and API for establishing relay transmission between client and next server in a chain through a `RelayServer` instance.
* Has API to handle both relay modes defined in the [RelayInstruction](https://github.com/ElbyFross/doloro-networking-framework/wiki/Instructions#relayinstruction)
   * `EstablishAutoRelayServer` - auto detectes what a relay mode required and establishes a server.
   * `EstablishBroadcastingRelayServer` - establishes a server that relay a broadcast from a server to the connected client.
   * `EstablishDuplexRelayServer` - establishes a server that relay a queries between clients and server.

# Links
### Projects
* [QueriesServer](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Examples/Servers/QueriesServer/Server.cs)

### Related pages
* [RelayInstruction](https://github.com/ElbyFross/doloro-networking-framework/wiki/Instructions#relayinstruction)
* [BaseServer](https://github.com/ElbyFross/doloro-networking-framework/wiki/BaseServer)