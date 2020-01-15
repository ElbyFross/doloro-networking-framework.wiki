# Remarks 
The abstract class that implemets a client API into the **Doloro Networking Framework**.

* Located at the `UniformClient` namespace.
* All clients inherited from that class.
* Manages clielnt's `RoutingTables`.
* Manages receiving encryption keys for `IEncryptionProvider` defined at the tables.
* Controls a process parameters.
* Implements an API for **multi-threading** app architecture that prevents freezes during queries.
* Provides transmission handlers of **Input** and **Output** lines.
* Provides **lines configurator** that increase stability and automize validation, system data exchange and other services between a client and server. Look for the `ConfigurateTransmissionLineAsync` method.
* Implements an API for handle queries' tasks:
   * receiving broadcast message via the `ReceiveDelayedAnswerViaPP`
   * enqueueing duplex queries via the `EnqueueDuplexQueryViaPP`
   * sending queries via the `OpenOutTransmissionLineViaPP`
   * receiving answers via the `ReceiveDelayedAnswerViaPP`

# Links
### Projects
* [ExampleClient](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Examples/ExampleClient/Client.cs)

### Related pages
* [Client API](https://github.com/ElbyFross/doloro-networking-framework/wiki/ClientAPI)
* [TransmissionLine](https://github.com/ElbyFross/doloro-networking-framework/wiki/TransmissionLine)
* [Ecryption](https://github.com/ElbyFross/doloro-networking-framework/wiki/Encryption)
* [Routing tables](https://github.com/ElbyFross/doloro-networking-framework/wiki/RoutingTable)