# Remarks
A class that provides an information about the line between client and server.
Provides an API for simplifying transmission management.
Provides services for automatic handling of the client tasks.

* Has two direction options: 
    * **In** - a transmission will receives messages from sender.
    * **Out** - a transmission will emmites messages.
* By default all the lines opening with `LogonConfig.Anonymous` and will try to connect to a target server as a **guest user**. For impersonate some certain user you should configure the line via the `TryLogonAs` method.
* The `pk` parameter with a client public encryption key added to the query provides to the server possibility to encrypt of an answer.



## Custom transmission handlers 
Use `UniformClient.BaseClient.ConfigurateTransmissionLine` method before using of the transmission line in case of develompment of some custom output transmission handler. It handles correct configuration of a line and auto exchange of public encryption keys between the client app and the server.

Look on the `HandlerOutputTransmisssionAsync` as on the example. [Source](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Core/DNFCore/UniformClient/Providers/PipesProvider/BaseClientPPHandlers.cs).

# Examples

## One way query
The following example demostrates the easy way to send a one way query (without receiving an answer from the server) with routing via a `RoutingTable` instance and login on the remote device by `LogonConfig`.

#### C# 
```
// Short way to send one way query.
// Opens a transmission line via the starndard DNS handler.
OpenOutTransmissionLineViaPP(SERVER_NAME, SERVER_PIPE_NAME). 

    // Adding query to line's queue.
    EnqueueQuery(new Query(  
        // Using a guest token from the routing instruction for authorization.   
        new QueryPart("token", paiInstruction.GuestToken), 
        new QueryPart("guid", "echo"),
        new QueryPart("NONE"))).

    // Connect instruction to provide auto-encryption via the RSA.
    SetInstructionAsKey(ref routingInstruction).    
   
    // Request remote logon. By default LogonConfig equal Anonymous (Guest) user. 
    TryLogonAs(routingInstruction.logonConfig); 
```

Where `paiInstruction` is an instance of the `PartialAuthorizedInstruction` passed logon process as a guest user.

## Duplex query
The following example handles a query that requests a public RSA key from the server. 

> Note that it's not a good case for encryption management. It's just an example. Use the features provided by the `Instuction`s and the `RoutingTable`s. That's much more easiest way.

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
    GetPKQuery, ServerAnswerHandler)

// The method used as delegate for handling of a server's answer.
void ServerAnswerHandler(TransmissionLine tl, object message)
{
      string messageS = message as string;
      Console.WriteLine("RSA Public Key recived:\n" +
          (messageS ?? "Message is null"));

      // Handle received key here.
}
```

## Receiving a broadcast message
The often situation when you have an broadcast server instance that sends some data to connected users. 

> Example: The [SessionProvider](https://github.com/ElbyFross/doloro-networking-framework/wiki/SessionProvider) has a public broadcasting server `guests` pipe that gives out guest tokens.

The **DNF** has implemented [BroadcastServer](https://github.com/ElbyFross/doloro-networking-framework/wiki/BroadcastServer) solution for covering such kind of tasks. The following example demostrates a way to receive a message from the broadcast server.

## Impersonation as user on a remote device
In case if you work into the private network then more likely your server has not public LSA policy and not allows connection of not trusted users to named pipes. In that situation for connection to a such server you client app must impersonate some trusted user registered in the OS.

The following example demonstrates the way to impersonate a line as an user.

#### C#
```
// Defining the logon parameters.
var logonConfig = new PipesProvider.Security.LogonConfig()
{
    domain = "workgroup",
    userName = "Mark",
    password = "samplePassword"
};

// Opening a transmission line to the server.
OpenOutTransmissionLineViaPP
    (SERVER_NAME, SERVER_PIPE_NAME).

    // Trying to login with described params.
    TryLogonAs(logonConfig);
```

Also note that any routing instruction has a `logonConfig` field that allows you to configure impersonation via the XML file of a routing table.

The following example provides a sample routing table with the defined logon config and the code using the `RoutingTable` during a line opening.

#### XML
```
<?xml version="1.0"?>
<RoutingTable xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <intructions>    
    <Instruction xsi:type="PartialAuthorizedInstruction">
      <title>Guest auth server</title>
      <commentary>Authority Server that maintaining broadcast of guest tokens.</commentary>
      <routingIP>localhost</routingIP>
      <pipeName>QueriesChanel</pipeName>
      <logonConfig>
        <userName>Mark</userName>
        <password>samplePassword</password>
        <domain>workgroup</domain>
      </logonConfig>
      <queryPatterns>
        <string />
      </queryPatterns>
      <encryption>true</encryption>
      <guestChanel>guest</guestChanel>
    </Instruction>
  </intructions>
</RoutingTable>
```
Now placing that XML file to the `APP_FOLDER/resources/routing/` directory.

> The follogin code should be placed into the class derived from the `UniformClient.BaseClient`.
#### C#
```
// Loading routing tables from the default `resources/routing/` directory.
LoadRoutingTables();

// Getting the instruction.
var inst = routingTable.intructions[0];

// Opening a transmission line to the server.
OpenOutTransmissionLineViaPP
    (inst.routingIP, inst.pipeName).
    TryLogonAs(inst.logonConfig;);
```

## Encryption by Instruction
Any transmission line can be encrypted for providing safety data exchange. More about encryption read at the [Encryption](https://github.com/ElbyFross/doloro-networking-framework/wiki/Encryption) article. The following example shows how to enable encryption of line by using the `RoutingTable` descriptor.

To enabling an encriptoion you shuold make a few steps:
* Set `true` to the `encruption` for at routing instruction used for the line.
* Bind the routing instuction to the line as a key to provide an access to the `AsymmetricEncryptionOperator`.
#### C#
```
var routingInstruction = new PartialAuthorizedInstruction()
{
   routingIP = "localhost",
   pipeName = "THB_QUERY_SERVER",
   logonConfig = new LogonConfig(null, null, "WORKGROUP"),
   title = "Query server",
   commentary = "Server that reciving all queries from clients" + 
                " and then forwarding them to target servers.",
   encryption = true,
   AsymmetricEncryptionOperator = new RSAEncryptionOperator(),
   guestChanel = "guests"
}

OpenOutTransmissionLineViaPP(SERVER_NAME, SERVER_PIPE_NAME). 
    EnqueueQuery(new Query(     // Adding query to line's queue.
        new QueryPart("token", GUEST_TOKEN), // Using recent recived guest token for authorization.
        new QueryPart("guid", "echo"),
        new QueryPart("ECHO"))).
    // Applying the instruction as an encryption key.
    SetInstructionAsKey(ref routingInstruction)
```

## Interrupting of current query
In that example the current active query will be interrupted manualy and then added to the end of the queue.

#### C#
```
// Starting some line.
TransmissionLine line = ...

// Enqueueing queries
line.EnqueueQuery(query0);
line.EnqueueQuery(query1);
line.EnqueueQuery(query2);

// Let a time to other threads.
// The line will start processing of the `query0`.
Thread.Sleep(5);

// Getting current active query.
var queryForDrop = line.LastQuery;

// Interrupting the first one that started.
line.Interrupted = true;

// Adding the interrupted query to the end of the queue.
line.EnqueueQuery(queryForDrop);
```

## Query insert
The following example shows how to interrupt a current query and insert some other on its place.

In that example we will force handling of the `GET PUBLICKEY` query with highest priority.
In case if some other query in processing then it will be interrupted and added to the end of queue.
#### C#
```
// Create base part of query for reciving of public RSA key.
UniformQueries.Query query = new UniformQueries.Query(
    new UniformQueries.QueryPart("token", pai.GuestToken),
    new UniformQueries.QueryPart("get"),
    new UniformQueries.QueryPart("publickey"),
    new UniformQueries.QueryPart("guid", pai.GetHashCode().ToString()));

// Requests waiting for the answer 
// before computing of the next query in queue.
query.WaitForAnswer = true;

// Getting line to prevent conflict.
TransmissionLine line = OpenOutTransmissionLineViaPP(pai.routingIP, pai.pipeName);

// Insert query to processing with termination of current query.
line.InsertQuery(query, true);
```

Note that example enables the `WaitForAnswer` querie's flag. That flags blocks executing a next query before the end of computing of the inserted one.

## Query attempts management
This example shows how to manage the count of current attempts for current active query.

Attempts management could be useful during development of some custom query handlers.
#### C#
```
// Some transmission line.
TransmissionLine line = ...

// Some handling code here.

// Operation is failed. Increments attempts count.
line++;

// Recall the query later.
```

# Links
### Projects
* [Example client](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Examples/ExampleClient/Client.cs)

### Related pages
* [RoutingTable](https://github.com/ElbyFross/doloro-networking-framework/wiki/RoutingTable)
* [Instructions](https://github.com/ElbyFross/doloro-networking-framework/wiki/Instructions)
* [General security](https://github.com/ElbyFross/doloro-networking-framework/wiki/General-security)
* [BroadcastServer](https://github.com/ElbyFross/doloro-networking-framework/wiki/BroadcastServer)
* [SessionProvider](https://github.com/ElbyFross/doloro-networking-framework/wiki/SessionProvider)