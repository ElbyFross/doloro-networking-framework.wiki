# Key points
The following article contains the key points that you should know for understanding a common ideas and rules of the **DNF**.

* DNF Client it's just an objects that implements the networking logic. It's shouldn't implements entire app's modules itself (like UI, or work with system, or filesystem).
* A single app can has a several client instances in case if you need.

# Development
In that article we will create a first client with support of an authentication system provided by the **AuthorityController** addon and integration of it to a some abstract UI app.

### Tasks 
* The app must be able to register new users at a `AuthorityProvider` server via provided network configs.
* The app must be able to logon as guest user at the server.
* The app must be able to logon as existed user at the server.

### Used frameworks
* [Uniform Data Operator](https://github.com/ElbyFross/uniform-data-operator) for providing uniform way to work with:
  * filesystem
  * databases
  * data structures architecture
  * asseblies
  * markup attributes

## Stage 0 : Import
Adding a refereces to a:
* **UniformDataOperator.dll**  - the framework described at the previous article.
* **UniformQueries.dll** - provides an API for works with a queries.
* **DNFCore.dll** - provides a base API of the **DNF**
* **AuthorityController** - provides an API and data structures for authority tasks.

## Stage 1 : Draft
Let's create a new class at the soulution. Nameing it like `SampleClient.cs`. Inheirting the class from the `UniformClient.BaseClient` abstract class.

#### C# `SampleClient.cs`
```
using System;
using System.Globalization;
using PipesProvider.Networking.Routing;
using UniformDataOperator.AssembliesManagement;
using UniformQueries;

namespace ExampleSolution
{
    /// <summary>
    /// Instance of this class will provide client features.
    /// </summary>
    public class SampleClient: UniformClient.BaseClient
    {
    }
}
```

## Stage 2: Singleton implementation
Our app will has only a single instance of the active client so we'll implement a singleton pattern to it.

#### C# `SampleClient.cs`
```
/// Reference to a current client provider.
/// Always returns not null result.
public static SampleClient Active
{
    get
    {
        if (active == null)
        {
            // Creating an instance.
            active = new SampleClient();
                    
            // Loading assemblies from a plugins' direcroty.
            AssembliesHandler.LoadAssemblies(
                AppDomain.CurrentDomain.BaseDirectory + "plugins\\");

            // Loading roting tables to define network map.
            LoadRoutingTables(
                AppDomain.CurrentDomain.BaseDirectory + "plugins\\");
        }
        return active;
    }
    protected set { active = value; }
}

/// Bufer that contains reference to current active client.
protected static SampleClient active;
```

## Stage 3: Registration handler
The following code provides a handler for registration query suitable for an our app. More complex apps could have more steps based on in-app events, etc.

Read more about the [USER NEW](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-NEW) query form the **AuthorityController** addon.

#### C# `SampleClient.cs`
```
/// Handle registration process.
private async void RegistationHandler(
   string LOGIN,
   string PASSWORD,
   string FIRST_NAME
   string LAST_NAME)
{
   // PREVALIDATE data here...

    // Following code is here.
}
```
Looking for suitable routing instruction among loaded routed tables.
Drops executing in case if routing instruction suitable for the query pattern not found.

* The `USER NEW` query from the `AuthorityController` addon requires using an `AuthorizedInstruction`. Read more about [Routing instructions](https://github.com/ElbyFross/doloro-networking-framework/wiki/Instructions).
* We defining a query pattern the similar to a core part of our query. Not includes params' values.


```
    // Detecting routing instruction suitable for user's queries.
    BaseClient.routingTable.TryGetRoutingInstruction(
        new Query(
            new QueryPart("new"),
            new QueryPart("user"),
            new QueryPart("token"),
            new QueryPart("guid")),
        out Instruction instruction);

    // Checks if an instruction is found.
    if (!(instruction is AuthorizedInstruction queriesChanelInstruction))
    {
        // Enable routing error message.
        MessageBox.Show(
            "Routing instruction for LOGON query not found.\n" +
            "Please be sure that you has PartialAuthorizedInstruction " +
            "that allow to share queries with user&logon parts");
        return;
    }
```

Check if instuction has a guest token. 
Request new in other case and wait till answer.
```
    // Check if instruction is has authorized guest token.
    if (!queriesChanelInstruction.IsPartialAuthorized)
    {
        // Try to logon.
        if (!await queriesChanelInstruction.TryToGetGuestTokenAsync(
            AuthorityController.Session.Current.TerminationTokenSource.Token))
        {
            MessageBox.Show("FAILED");
            return;
        }
    }
```
Building the [USER NEW](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-NEW) query.

> `LOGIN`, `PASSWORD`, `FIRST_NAME`, `LAST_NAME` is a user's params shared to the handler.

```
    var query = new Query(
       // Enable encryption
       new Query.EncryptionInfo(),

       // Add query stamp.
       new QueryPart("token", queriesChanelInstruction.GuestToken),
       new QueryPart("guid", "logScr_RegReq"),

       // Add core data.
       new QueryPart("new"),
       new QueryPart("user"),
       new QueryPart("login", LOGIN),
       new QueryPart("password", PASSWORD),

       // Add personal info.
       new QueryPart("fn", FIRST_NAME),
       new QueryPart("ln", LAST_NAME),

       // Add device stamp.
       new QueryPart("os", Environment.OSVersion.VersionString),
       new QueryPart("mac", PipesProvider.Networking.Info.MacAdsress),
       new QueryPart("stamp", DateTime.Now.ToBinary().ToString());
```

Sending the query to the server as duplex query via the `BaseClient.EnqueueDuplexQueryViaPP` API method.
This methods 
```
   // Bufer that will contains a received answer from a server.
   UniformQueries.Query receivedAnswer = null;

   // Send a query to server.
   BaseClient.EnqueueDuplexQueryViaPP(
       queriesChanelInstruction.routingIP,
       queriesChanelInstruction.pipeName,
       query),

       // Delegate that will be invoked when query will fulfilled.
       delegate (TransmissionLine line, Query answer)
       {
           receivedAnswer = answer;
       });
```
Waiting until a server send answer to the client.
```
    while (receivedAnswer == null)
    {
        await Task.Delay(5);
    }
```
Handling an answer message. 

A first parameter shared via the query you can get using the `First.PropertyValueString` property. Use a `try catch` block to prevent exception in case if answer has no parameters or it not a string formatted.
```
    // Trying to get message
    string message = null;
    try { message = receivedAnswer.First.PropertyValueString; } catch { }

    // If received error.
    if (message != null)
    {
        if(message.StartsWith("error", StringComparison.OrdinalIgnoreCase))
        {
            // Handle error message.
        }
        else
        {
            // Logon success.
        }
    }
```

## Stage 4: Logon handler
The following code provides a simple methods for handliung logon process.

Read more about the [USER LOGON](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-LOGON) query form the **AuthorityController** addon.

#### C# `SampleClient.cs`
```
/// Handle logon process.
private async void LogonHandler(
    string LOGIN, 
    string PASSWORD)
{
    // Next code is here.
} 
```
Looking for suitable routing instruction among loaded routed tables.
Drops executing in case if routing instruction suitable for the query pattern not found.

* The `USER LOGON` query from the `AuthorityController` addon requires using an `AuthorizedInstruction`. Read more about [Routing instructions](https://github.com/ElbyFross/doloro-networking-framework/wiki/Instructions).

```
    // Detecting routing instruction suitable for user's queries.
    BaseClient.routingTable.TryGetRoutingInstruction(
        new Query(
            new QueryPart("logon"),
            new QueryPart("user"),
            new QueryPart("token"),
            new QueryPart("guid")),
        out Instruction instruction);

    if (!(instruction is AuthorizedInstruction queriesChanelInstruction))
    {
        // Enable routing error message.
        MessageBox.Show("Routing instruction for the LOGON query not found.\n" +
            "Please be sure that you has AuthorizedInstruction " +
            "that allows to share queries with user&logon parts");
        return;
    }
```
```
    // Set entry data.
    queriesChanelInstruction.authLogin = (string)logonScreen.logonPanel.Login.Clone();
    queriesChanelInstruction.authPassword = logonScreen.logonPanel.Password;
```
Requesting logon for the instruction. Subscribing at the task finish event.
```
    // Request logon
    queriesChanelInstruction.TryToLogonAsync(null, 
        AuthorityController.Session.Current.TerminationTokenSource.Token);

    queriesChanelInstruction.LogonHandler.ProcessingFinished += LogonFinishedCallback;
```
Declaring markers for thread and state control.
```
    bool answerReceived = false;
    object sharedMessage = null;
```

Define a  callback that will be called when the server returns an answer.
```
    void LogonFinishedCallback(Executable.QueryProcessor _, bool result, object message)
    {
        // Unsubscribe from events.
        queriesChanelInstruction.LogonHandler.ProcessingFinished -= LogonFinishedCallback;

        // Buferize result.
        sharedMessage = message;

        // Unlocking thread.
        answerReceived = true;
    }
```

Wait untill a server answer.
```
    // Waiting for a result for the async task.
    while (!answerReceived)
    {
        await Task.Delay(5);
    }
```

Clear the secret data from the instruction.
```           
    queriesChanelInstruction.authPassword = null;
```

Check if the authorization passed success.
```
    if (queriesChanelInstruction.IsFullAuthorized)
    {
       // Client is authorized as user.
    }
    else
    {
        // Handle an error message from the `stringMessage` field.
    }
```

## Stage 5: Binding to the abstract UI module
The following code considering UI module of the app like a based on some abstract framework.
> You can look at real client app form the [Datum Point](https://github.com/ElbyFross/datum-point) project. It based at the **WPF**, [WPFH](https://github.com/ElbyFross/wpf-handler) and [DNF](https://github.com/ElbyFross/doloro-networking-framework) framworks. The client part available by this [link](https://github.com/ElbyFross/datum-point/tree/master/Apps/Clients/DatumPoint).

#### C# `ClientUIModule`
```
public class UIHandler : SomeUIFramwork
{
    // Fields binded to a logon form UI.
    public string logonPanel_login;
    public string logonPanel_password;
    
    // Fields binded to the registration form UI.
    public string registrationPanel_login;
    public string registrationPanel_password;
    public string registrationPanel_firstName;
    public string registrationPanel_lastName;
 
    // Handler that been called when login button clicked.
    public async void OnLoginButtonClickAsync()
    {
        // Sending the request via the client
        await ExampleClient.Active.LogonHandler(
           logonPanel_login,
           logonPanel_password);
        
        // Handle post-logon tasks here. 
    }

    // Handler that been called when registration form
    // confirmation button will clicked.
    public async void OnRegButtonClickAsync()
    {
        // Sending the request via the client
        await ExampleClient.Active.LogonHandler(
           registrationPanel_login,
           registrationPanel_password,
           registrationPanel_firstName,
           registrationPanel_lastName);

        // Handle post-registration tasks here.

        // Note that in case of success used routed 
        // instruction already loged on as the user.
    }
}
```

# Summary
### Implemented API:

| Method | Description |
| :---: | --- |
| `RegistationHandler` | Request creating of a new usere at authority server. * |
| `LogonHandler` | Logon as existed user. * |
| `SampleClient.Active` | Returns instantiated client copy. Create new one in case if not existed. |

Member market with a `*` focused to the [SessionProvider](https://github.com/ElbyFross/doloro-networking-framework/wiki/SessionProvider) or similar server based on features implemented by the **AuthorityConctoller** addon.

### Implemented automated actions:
- The client loading assemblies from the `APP FOLDER/plugins/` directory.
- The client loading routing tables from the `APP FOLDER/plugins/` and `APP FOLDER/resources/routing/` directories.

# Links
### Projects
* [ExampleClient](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Examples/ExampleClient/Client.cs)
* The [Datum Point](https://github.com/ElbyFross/datum-point/tree/master/Apps/Clients/DatumPoint) project (link to client's solution) powered by the **DNF**

### Related pages
* [BaseClient](https://github.com/ElbyFross/doloro-networking-framework/wiki/BaseClient)
* [TransmissionLine](https://github.com/ElbyFross/doloro-networking-framework/wiki/TransmissionLine)
* [RoutingTable](https://github.com/ElbyFross/doloro-networking-framework/wiki/RoutingTable)

### See also
* [First client app](https://github.com/ElbyFross/doloro-networking-framework/wiki/First-client-app)
* [First server app](https://github.com/ElbyFross/doloro-networking-framework/wiki/First-server-app)