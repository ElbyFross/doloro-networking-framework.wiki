# Remarks
An `IQueryHandler` that logons by user's entry params.

* Located at the `AuthorityController.Queries` namespace into the `USER_LOGON` class.
* Stores the profile in a local file system via the `API.LocalUsers`.
* Stores the profile on an **SQL** server in case if `UniformDataOperator.Sql.SqlOperatorHandler.Active` isn't null.

## Query results
In case of success returns:
* A session token for the user. 
* An expire time for the token.
* A list of rights provided to the user.

In case of fail returns an error message available by the `ANSWER.First.PropertyValueString`. Where the `ANSWER` is a `Query` received by the query handler.

## Query processor
A logon process is a complex bunch of tasks that should be fulfilled:
* The logon session is temporary, so the user must relog after they expire token's time.
* The logon process require sharing a banch of system params.

For simplifying of the that process the `USER LOGON` has an implemented automatic `QueryProcessor` that handles all the tasks.



# Examples
## Manual

#### C#
```
```

## Query processor
The following example shows logon process via an automatic `AuthQueryProcessor` from the `UniformQueries.Executable.Security` namespace.

#### C#
```
// Create new processor that provide logon operation.
var processor = new USER_LOGON.LogonProcessor();

// Sign up on a callback that will be called when logon operation will be finished.
processor.ProcessingFinished += delegate (
    UniformQueries.Executable.QueryProcessor _,
    bool result,
    object message)
{
    // Buferize data.
    operationResult = result;
    recivedMessage = message as string;

    Console.WriteLine("LOGON FINISHED | TOKEN:" + recivedMessage);

    // Continue thread.
    operationCompleted = true;
};

// Request logon.
processor.TryToLogonAsync(
    GUEST_TOKEN
    LOGIN,
    PASSWORD,
    SERVER_IP,
    PIPE_NAME);
```

* Where the `GUEST_TOKEN` is a token with a guest rights provided to a client app by the `SeesionProvider` server or other tokens provider.
* Where the `LOGIN` and `PASSWORD` is a logon params by a user.
* Where the `SERVER_IP` is an ip adress or the name of the computer into a local network.
* Where the `PIPE_NAME` is a name of the named pipe started on the server.

# Links
### Projects
### Related pages