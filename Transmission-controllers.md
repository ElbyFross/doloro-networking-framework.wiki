# Remarks
Transmission controller is an automatized handler of server loops. It configurates server loop that controls foollowing features:
* Configurating and establishing a server instance.
* Opening of a transmission chanel.
* Waiting for clients.
* Handling errors.
* Implementing of multi threads architecture.
* Handling controller behavior.

For different tasks implementing different controllers.

# Overview
The following article overviews all the controllers implemeted by the **PipesProvider**.

## BaseServerTransmissionController
A controller that contains metadata about server instance and provides an API to manage it.

* The base class for any **TransmissionController**.

## ClientToServerTransmissionController
A controller that provides data transmission from a client to a server.

* Implemets configurated server loops.
* For transmission handling responsible the `PipesProvider.Handlers.DNS.ClientToServerAsync` handler. The source is [here](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Core/PipesProvider/Handlers/DNS.cs).


## ServerToClientTransmissionController
A controller that provides data transmission from a server to a client.

* Implemets configurated server loops.
* For transmission handling responsible the `PipesProvider.Handlers.DNS.ServerToClientAsync` handler. The source is [here](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Core/PipesProvider/Handlers/DNS.cs).

## BroadcastTransmissionController
A transmission controller that suituable for broadcast. An every connection will calls `GetMessage` handler that can share scripted or constant data.

* Set your message generator the to `GetMessage` handler to define what a message will broadcasted to clients.
* Implemets configurated server loops.
* For transmission handling responsible the `PipesProvider.Handlers.DNS.BroadcastAsync` handler. The source is [here](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Core/PipesProvider/Handlers/DNS.cs).

# Links
## Projects
* [DNS handlers](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Core/PipesProvider/Handlers/DNS.cs) source

## Related pages
* [Server API](https://github.com/ElbyFross/doloro-networking-framework/wiki/ServerAPI)