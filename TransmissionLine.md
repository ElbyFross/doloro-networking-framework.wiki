# Remarks
A class that provides an information about the line between client and server.
Provides an API for simplifying transmission management.
Provides services for automatic handling of the client tasks.

* Has two direction options: 
    * **In** - a transmission will receives messages from sender.
    * **Out** - a transmission will emmites messages.


## Custom transmission handlers 
Use `UniformClient.BaseClient.ConfigurateTransmissionLine` method before using of the transmission line in case of develompment of some custom output transmission handler. It handles correct configuration of a line and auto exchange of public encryption keys between the client app and the server.

Look on the `HandlerOutputTransmisssionAsync` as on the example. [Source](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Core/DNFCore/UniformClient/Providers/PipesProvider/BaseClientPPHandlers.cs).

# Exaples

## Query insert

## Interrupting of current query

## Query attemnts management

## Impersonation as user on a remote device

## Encryption by Instruction

## Complex line

# Links
### Projects
* [Example client](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Examples/ExampleClient/Client.cs)

### Related pages
* [RoutingTable](https://github.com/ElbyFross/doloro-networking-framework/wiki/RoutingTable)
* [Instructions](https://github.com/ElbyFross/doloro-networking-framework/wiki/Instructions)
* [General security](https://github.com/ElbyFross/doloro-networking-framework/wiki/General-security)