# Remarks
An `IQueryHandler` that ends up the session of a token that impersonates some user. 

* Located at the `AuthorityController.Queries` namespace into the `USER_LOGOFF` class.
* Not finalises other tokens provided for that user that allows to logoff by a single device and left other sessions opened.

## Qyery's parts
The query must contains all the listed parameters.

| Keyword | Description |
| --- | --- |
| user | Null |
| logoff | Null |
| token | A session token that impersonate the user that should be logoffed. |


## Query results
Not returns a result to a client app.

# Examples
## Manual logoff
The following example finalize session by sending a query to the [SessionProvider](https://github.com/ElbyFross/doloro-networking-framework/wiki/SessionProvider) server.

#### C#
```
// Biling the logoff query.
var query = new UniformQueries.Query(
        true,
        new UniformQueries.QueryPart("token", TOKEN),
        new UniformQueries.QueryPart("guid", "logoff"),
        new UniformQueries.QueryPart("user"),
        new UniformQueries.QueryPart("logoff"))

// Sending the query to the server.
BaseClient.OpenOutTransmissionLineViaPP(
    SERVER_IP, PIPE_NAME).
    SetInstructionAsKey(ref instruction).
    EnqueueQuery(query);

// Drop token.
toServerInst.LogonHandler.Token = null;
```

* Where the `SERVER_IP` is an ip adress or the name of the computer into a local network.
* Where the `PIPE_NAME` is a name of the named pipe started on the server.
* Where the `TOKEN` is a token with a guest rights provided to a client app by the `SessionProvider` server or other tokens provider.

## Logoff via a AuthorizedInstruction and ParticalAuthorizedInstruction
The following example showing up like to finalize a session of the auth-instruction.

#### C#
```
// Detecting a routing instruction suitable for user's queries.
BaseClient.routingTable.TryGetRoutingInstruction(
    new UniformQueries.Query(
        new UniformQueries.QueryPart("logoff"),
        new UniformQueries.QueryPart("user"),
        new UniformQueries.QueryPart("token"),
        new UniformQueries.QueryPart("guid")),
    out Instruction instruction);
if (!(instruction is AuthorizedInstruction toServerInst))
{
    // Loggin an invalid cast error message.
    Console.WriteLine("Routing instruction for LOGOFF query not found.\n" +
        "Please be sure that you has PartialAuthorizedInstruction" +
        "that allow to share queries with user&logoff parts");
    return;
}

// Request user logoff.
BaseClient.OpenOutTransmissionLineViaPP(
    toServerInst.routingIP, toServerInst.pipeName).
    SetInstructionAsKey(ref instruction).EnqueueQuery(
    new UniformQueries.Query(
        true,
        new UniformQueries.QueryPart("token", toServerInst.AuthorizedToken),
        new UniformQueries.QueryPart("guid", "logoff"),
        new UniformQueries.QueryPart("user"),
        new UniformQueries.QueryPart("logoff")));

// Drop token.
toServerInst.LogonHandler.Token = null;
```

# Related links
### Projects
* [MainWindow](https://github.com/ElbyFross/datum-point/blob/master/Apps/Clients/DatumPoint/UI/Windows/MainWindow.xaml.cs) from the [Datum Point](https://github.com/ElbyFross/datum-point). Look at the `LogoutButton_Click` method.

### Related pages
* [Instructions](https://github.com/ElbyFross/doloro-networking-framework/wiki/Instructions)
* [SessionProvider server](https://github.com/ElbyFross/doloro-networking-framework/wiki/SessionProvider)
* [QueryContriner](https://github.com/ElbyFross/doloro-networking-framework/wiki/QueryContriner)
* [TransmissionLine](https://github.com/ElbyFross/doloro-networking-framework/wiki/TransmissionLine)
* [LocalUsers](https://github.com/ElbyFross/doloro-networking-framework/wiki/AC-LocalUsers)
* [SqlOperatorHandler](https://github.com/ElbyFross/uniform-data-operator/wiki/SqlOperatorHandler)