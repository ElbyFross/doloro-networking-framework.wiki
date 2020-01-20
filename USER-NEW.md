# Remarks
An `IQueryHandler` that creates a new user.

* Located at the `AuthorityController.Queries` namespace into the `USER_NEW` class.
* Stores the profile in a local file system via the `API.LocalUsers`.
* Stores the profile on an **SQL** server in case if `UniformDataOperator.Sql.SqlOperatorHandler.Active` isn't null.

## Query's parts
The query must contains all the listed parameters.

| Keyword | Description |
| --- | --- |
| user | Null |
| new | Null |
| login | A user's login. |
| password | A user's password. |
| fn | First name of an user. |
| ln | Last name of an user. |
| os | An operating system installed on the computer where started a client app. |
| mac | A MAC-address of the computer where started a client app. | 
| stamp | A time stamp when the query occurs. |
| token | A guest token provided to a client app. |
| guid | An unique GUID of the query. |


## Query results
In case if registration process passed success then trying to auto-logon the new user via the [USER LOGON](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-LOGON).

In case of fail returns an error message available by the `ANSWER.First.PropertyValueString`. Where the `ANSWER` is a `Query` received by the query handler.

# Example
The following example creates a new user by sending a query to the [SessionProvider](https://github.com/ElbyFross/doloro-networking-framework/wiki/SessionProvider) server.

#### C#
```
// Creating a query with filling all the parts 
// required for the query processing at the server.
var query = new Query(
    new QueryPart("token", CLIENT_TOKEN),
    new QueryPart("guid", Guid.NewGuid().ToString()),

    new QueryPart("user"),
    new QueryPart("new"),

    new QueryPart("login", login),
    new QueryPart("password", password),
    new QueryPart("fn", fn),
    new QueryPart("ln", ln),

    new QueryPart("os", Environment.OSVersion.VersionString),
    new QueryPart("mac", PipesProvider.Networking.Info.MacAdsress),
    new QueryPart("stamp", DateTime.Now.ToBinary().ToString())
);
```

* Where `CLIENT_TOKEN` is an unique session token provided to an app\user by the `SessionProvider` server or by some custom equivalent.
* Where `login` and `password` fields is a logon information.
* Where `fn` is a first name of the user and `ln` is a last name of the user.

Sending the built query to the server and handling an answer.
#### C#
```
// Start reciving clent line.
UniformClient.BaseClient.EnqueueDuplexQueryViaPP(

    // Request connection to localhost server via main pipe.
    SERVER_IP, PIPE_NAME,

    query,

    // A handler that recives an answer form the server.
    (PipesProvider.Client.TransmissionLine line, Query answer) =>
    {
        // Getting the first parameter from the received query.
        var firstProp = answer.First.PropertyValueString;

        // Checking if the answer is error.
        bool isFailed = firstProp.StartsWith("error", StringComparison.OrdinalIgnoreCase);

        // Log error.
        if (isFailed)
        {
            Console.WriteLine("Registration failed. Server answer:" + firstProp);
            return;
        }

        // Handle the answer here.
    });
```

* Where the `SERVER_IP` is an ip adress or the name of the computer into a local network.
* Where the `PIPE_NAME` is a name of the named pipe started on the server.
* `query` is a `Query` instance from the previous example.  

# Related links
### Projects
* [UDO Tests](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Tests/ACTests/Tests/UDO.cs) from the [ACTests](https://github.com/ElbyFross/doloro-networking-framework/tree/master/Tests/ACTests). Look at the `NewUser` method.
* [MainWindow](https://github.com/ElbyFross/datum-point/blob/master/Apps/Clients/DatumPoint/UI/Windows/MainWindow.xaml.cs) from the [Datum Point](https://github.com/ElbyFross/datum-point). Look at the `LogonScreen_RegistrationButton` method.
### Related pages
* [Instructions](https://github.com/ElbyFross/doloro-networking-framework/wiki/Instructions)
* [SessionProvider server](https://github.com/ElbyFross/doloro-networking-framework/wiki/SessionProvider)
* [Query](https://github.com/ElbyFross/doloro-networking-framework/wiki/Query)
* [TransmissionLine](https://github.com/ElbyFross/doloro-networking-framework/wiki/TransmissionLine)
* [LocalUsers](https://github.com/ElbyFross/doloro-networking-framework/wiki/AC-LocalUsers)
* [SqlOperatorHandler](https://github.com/ElbyFross/uniform-data-operator/wiki/SqlOperatorHandler)
* [User](https://github.com/ElbyFross/doloro-networking-framework/wiki/AC-User)