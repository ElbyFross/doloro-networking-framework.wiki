# Remarks
A class that provides an information about the line between client and server.
Provides an API for simplifying transmission management.
Provides services for automatic handling of the client tasks.

* Has two direction options: 
    * **In** - a transmission will receives messages from sender.
    * **Out** - a transmission will emmites messages.
*


## Custom transmission handlers 
Use `UniformClient.BaseClient.ConfigurateTransmissionLine` method before using of the transmission line in case of develompment of some custom output transmission handler. It handles correct configuration of a line and auto exchange of public encryption keys between the client app and the server.

Look on the `HandlerOutputTransmisssionAsync` as on the example. [Source](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Core/DNFCore/UniformClient/Providers/PipesProvider/BaseClientPPHandlers.cs).

# Examples

## One way query

## Duplex query
The following example handles a query that requests a public RSA key from the server. 
This will allow to encrypt queries and internal data before transmission in future.

The `pk` parameter with a client public encryption key added to the query provides to the server possibility to encrypt of an answer.
#### C#
```
// Building the GET TOKEN query.
Query GetPKQuery = new Query(
    new QueryPart("guid", "WelomeGUID"),
    new QueryPart("token", "InvalidToken"),
    new QueryPart("get"),
    new QueryPart("publickey"));

// Opens duplex chanel. At first the line will send the query to a server
// and after that will listen to its answer.
// When answer will receive it will redirected to the callback.
EnqueueDuplexQueryViaPP(SERVER_NAME, SERVER_PIPE_NAME, 
    GetPKQuery, ServerAnswerHandler_RSAPublicKey).
    // Trying to logon with the logon configs defined for the routing instuction.
    TryLogonAs(routingInstruction.logonConfig);

// The method used as delegate for handling of a server's answer.
void ServerAnswerHandler_RSAPublicKey(TransmissionLine tl, object message)
{
      string messageS = message as string;
      Console.WriteLine("RSA Public Key recived:\n" +
          (messageS ?? "Message is null"));

      // Handle received key here.
}
```

## Query insert

## Interrupting of current query

## Query attemnts management

## Impersonation as user on a remote device

## Encryption by Instruction

## Complex line
#### C#
```
OpenOutTransmissionLineViaPP(SERVER_NAME, SERVER_PIPE_NAME). // Opern transmission line via starndard DNS handler.
    EnqueueQuery(new Query(     // Adding query to line's queue.
        new QueryPart("token", ((PartialAuthorizedInstruction)routingInstruction).GuestToken), 
        new QueryPart("guid", "echo"),
        new QueryPart("ECHO"))).
    SetInstructionAsKey(ref routingInstruction).        // Connect instruction to provide auto-encryption via RSA.
    TryLogonAs(routingInstruction.logonConfig);         // Request remote logon. By default LogonConfig equal Anonymous (Guest) user.
```

# Links
### Projects
* [Example client](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Examples/ExampleClient/Client.cs)

### Related pages
* [RoutingTable](https://github.com/ElbyFross/doloro-networking-framework/wiki/RoutingTable)
* [Instructions](https://github.com/ElbyFross/doloro-networking-framework/wiki/Instructions)
* [General security](https://github.com/ElbyFross/doloro-networking-framework/wiki/General-security)