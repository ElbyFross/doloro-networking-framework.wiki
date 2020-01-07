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
A logon process is a complex bunch of tasks that should be fulfilled. For simplifying of the that process the `USER LOGON` has an implemented automatic `QueryProcessor` that handles all the tasks.

Handled issues:
* The logon session is temporary, the user must relog after token expire. The processor holds the data that allows t odetermain the current state.
* The logon process require sharing a list of system params. The processor collects all required data by itself and adds it to the query.
* The logon query demands fulfilling a lot of steps before executing besides query build. The processor manages server existence, connection, data exchange, error handling and states control.
* The processor provides holds a data received like an answer from the server and API to handle it.



The implemented `QueryProcessor` implements `AuthQueryProcessor` interface.

# Examples
## Manual

#### C#
```
```

## Query processor
The following example shows logon process via an automatic `AuthQueryProcessor` from the `UniformQueries.Executable.Security` namespace.

#### C#
```
// Create new processor that handles logon.
var processor = new USER_LOGON.LogonProcessor();

// Sign up on a callback that will be called when logon operation is finished.
processor.ProcessingFinished += delegate (
    UniformQueries.Executable.QueryProcessor _,
    bool result,
    object message)
{
    if(result)
        Console.WriteLine("LOGON FINISHED | TOKEN:" + recivedMessage);
    else
        Console.WriteLine("LOGON FAILED");
};

// Request logon via the processor.
processor.TryToLogonAsync(
    GUEST_TOKEN
    LOGIN,
    PASSWORD,
    SERVER_IP,
    PIPE_NAME);
```

* Where the `GUEST_TOKEN` is a token with a guest rights provided to a client app by the `SeesionProvider` server or other tokens provider.
* Where the `LOGIN` and `PASSWORD` is a user's logon params.
* Where the `SERVER_IP` is an ip adress or the name of the computer into a local network.
* Where the `PIPE_NAME` is a name of the named pipe started on the server.

# Links
### Projects
* Manual logon at [UDO Tests](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Tests/ACTests/Tests/UDO.cs) from the [ACTests](https://github.com/ElbyFross/doloro-networking-framework/tree/master/Tests/ACTests). Look at the `UserLogon_Valid` or the `UserLogon_Invalid` methods.
* Logon via the processor at [UDO Tests](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Tests/ACTests/Tests/QueryProcessors.cs) from the [ACTests](https://github.com/ElbyFross/doloro-networking-framework/tree/master/Tests/ACTests). Look at the `Logon` method.
* [MainWindow](https://github.com/ElbyFross/datum-point/blob/master/Apps/Clients/DatumPoint/UI/Windows/MainWindow.xaml.cs) from the [Datum Point](https://github.com/ElbyFross/datum-point). Look at the `LogonScreen_LoginButton` method.
### Related pages
* [Signing up a new user](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-NEW)
* [Getting a guest token](https://github.com/ElbyFross/doloro-networking-framework/wiki/GET-GUEST-TOKEN)
* [SessionProvider](https://github.com/ElbyFross/doloro-networking-framework/wiki/SessionProvider)