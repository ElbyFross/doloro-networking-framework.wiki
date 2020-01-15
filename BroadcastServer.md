# Remarks
A ready to use server solution provided in the **Standard** package of the **DoloroNetworkingFramework**.

* Located at the `UniformServer.Standard` namespace.
* Derived from the `BaseServer`.
* Implements an API for establishment of broadcast server that will sending a message to a connected client as soon as it will be connected.

# Example
The following example shows how to start broadcast of guest tokens.

#### C#
```
UniformServer.Standard.BroadcastServer.StartBroadcastingViaPP(
                PIPE_NAME,
                PipesProvider.Security.SecurityLevel.Anonymous,
                AuthorityController.API.Tokens.AuthorizeNewGuestToken,
                1);
```
* Where the `PIPE_NAME` is a name of the pipe that will be started.
* `1` is a count of started channels. Increase an amount in case of high traffic.

# Links
### Projects
* [SessionProvider](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Examples/Servers/SessionProvider/Server.cs)

### Related pages
* [BaseServer](https://github.com/ElbyFross/doloro-networking-framework/wiki/BaseServer)