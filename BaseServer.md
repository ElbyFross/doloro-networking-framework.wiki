# Remarks
The abstract class that implemets a server API into the **Doloro Networking Framework**.

- Located at the `UniformServer` namespace. 
- All servers inherited from that class.
- Controls a process parameters.
- Implements an API for multi-threading app architecture.
- Provides transmission handlers of Input and Output lines.
- Implements API for sending answers to the client via the `SendAnswerViaPP` method.
- Handles receiving queries by the `PipesProvider.Handlers.Queries.ProcessingAsync` handler.

# Links
### Related pages
#### Basic:
* [RelayServer](https://github.com/ElbyFross/doloro-networking-framework/wiki/RelayServer)
* [BroadcastServer](https://github.com/ElbyFross/doloro-networking-framework/wiki/BroadcastServer)
#### Complex:
* [QueriesServer](https://github.com/ElbyFross/doloro-networking-framework/wiki/QueriesServer)
* [SessionProvider](https://github.com/ElbyFross/doloro-networking-framework/wiki/SessionProvider)