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

# Links
### Project
* [ExampleClient](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Examples/ExampleClient/Client.cs)
* The [Datum Point](https://github.com/ElbyFross/datum-point/tree/master/Apps/Clients/DatumPoint) project (link to client's solution) powered by the **DNF**

### Related pages
* [BaseClient](https://github.com/ElbyFross/doloro-networking-framework/wiki/BaseClient)
* [TransmissionLine](https://github.com/ElbyFross/doloro-networking-framework/wiki/TransmissionLine)
* [RoutingTable](https://github.com/ElbyFross/doloro-networking-framework/wiki/RoutingTable)