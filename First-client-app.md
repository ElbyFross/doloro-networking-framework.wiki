# Key points
The following article contains the key points that you should know for understanding a common ideas and rules of the **DNF**.

* DNF Client it's just an objects that implements the networking logic. It's shouldn't implements entire app's modules itself (like UI, or work with system, or filesystem).
* A single app can has a several client instances in case if you need.

# Development
In that article we will create a first client and integrate it to the some abstract UI app.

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
            AssembliesHandler.LoadAssemblies(AppDomain.CurrentDomain.BaseDirectory + "plugins\\");

            // Loading roting tables to define network map.
            LoadRoutingTables(AppDomain.CurrentDomain.BaseDirectory + "plugins\\");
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

```
/// Handle registration process.
private async void RegistationHandler(
   string LOGIN,
   string PASSWORD,
   string FIRST_NAME
   string LAST_NAME)
{
   // PREVALIDATE data here...
```
Looking for sutable routing instruction among loaded routed tables.
Drops executing in case if routing instruction suitable for the query pattern not found.

* The `USER NEW` query from the `AuthorityController` addon requires using an `AuthorizedInstruction`. Read more about [Routing instructions](https://github.com/ElbyFross/doloro-networking-framework/wiki/Instructions),
* We defining a query pattern the similar to a core part of our query. Not includes params' values.

More about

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

// Check if instuction has a guest token. 
// Request new in other case and wait till answer.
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
```
} // Method close.
```

## Stage 4: Logon handler
#### C#
```
#region Logon screen callbacks
/// <summary>
/// Handle logon process.
/// </summary>
/// <param name="sender"></param>
private async void LogonScreen_LoginButton(object sender, RoutedEventArgs e)
{
    // Lock screen until lockon confiramtion. 
    overlay.Lock("Authorization", main);//, controlPanel, canvas, logonScreen);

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

    // Set entry data.
    queriesChanelInstruction.authLogin = (string)logonScreen.logonPanel.Login.Clone();
    queriesChanelInstruction.authPassword = logonScreen.logonPanel.Password;

    // Request logon
    queriesChanelInstruction.TryToLogonAsync(null, AuthorityController.Session.Current.TerminationTokenSource.Token);
    queriesChanelInstruction.LogonHandler.ProcessingFinished += LogonFinishedCallback;

    bool answerReceived = false;
    bool logonResult = false;
    object sharedMessage = null;

    // A callback that will be called when the server returns an answer.
    void LogonFinishedCallback(Executable.QueryProcessor _, bool result, object message)
    {
        // Unsubscribe from events.
        queriesChanelInstruction.LogonHandler.ProcessingFinished -= LogonFinishedCallback;

        // Buferize result.
        logonResult = result;
        sharedMessage = message;

        // Unlocking thread.
        answerReceived = true;

    }

    // Waiting for a result for the async task.
    while (!answerReceived)
    {
        await Task.Delay(5);
        //System.Threading.Thread.Sleep(5);
    }

           
    // Clear data.
    //queriesChanelInstruction.authLogin = null;
    queriesChanelInstruction.authPassword = null;
            
    // Unlock overlay. Drop if operation was canceled
    try { overlay.Unlock(); } catch { return; }

    // Wait till end of blue animation.
    await Task.Delay(overlay.lockAnimationDuration.Add(overlay.lockAnimationDuration));

    // If success logoned.
    if (queriesChanelInstruction.IsFullAuthorized)
    {
        await DisableLogonScreenAsync();

        // Impersionate like authorized user.
        await ImpersonateUserAsync(queriesChanelInstruction.authLogin, queriesChanelInstruction);
    }
    else
    {
        // Drop auth data.
        logonScreen.logonPanel.Password = "";
    }            

    // Operate shared message if exist.
    if (sharedMessage != null)
    {
        #region Try to convert message to string
        string stringMessage = null;
        if (sharedMessage is UniformQueries.QueryPart messageQP)
        {
            stringMessage = messageQP.PropertyValueString;
        }
        else if(sharedMessage is string messageS)
        {
            stringMessage = messageS;
        }
        #endregion

        #region Log message
        if (!string.IsNullOrEmpty(stringMessage))
        {
            // If received error.
            if (stringMessage.StartsWith("error", StringComparison.OrdinalIgnoreCase))
            {
                int messageStartIndex = stringMessage.IndexOf(':');
                if (messageStartIndex != -1 && stringMessage.Length > messageStartIndex + 1)
                {
                    logonScreen.logonPanel.ErrorMessage = stringMessage.Substring(messageStartIndex + 1).Trim();
                }
                else
                {
                    logonScreen.logonPanel.ErrorMessage = stringMessage;
                }
            }
        }
```
```
    } // Message handling close.
} // Method close.
```

# Links
### Project
* [ExampleClient](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Examples/ExampleClient/Client.cs)
* The [Datum Point](https://github.com/ElbyFross/datum-point/tree/master/Apps/Clients/DatumPoint) project (link to client's solution) powered by the **DNF**

### Related pages
* [BaseClient](https://github.com/ElbyFross/doloro-networking-framework/wiki/BaseClient)
* [TransmissionLine](https://github.com/ElbyFross/doloro-networking-framework/wiki/TransmissionLine)
* [RoutingTable](https://github.com/ElbyFross/doloro-networking-framework/wiki/RoutingTable)