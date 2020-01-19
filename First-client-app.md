# Key points
The following article contains the key points that you should know for understanding a common ideas and rules of the **DNF**.

* DNF Client it's just an objects that implements the networking logic. It's shouldn't implements entire app's modules itself (like UI, or work with system, or filesystem).
* A single app can has a several client instances in case if you need.

# API overview
That article provide an API overview. There is provided only the base parts. Mostly avoids direct examples because them provided in detailed format by attached links or included projects.

## Routing to the server
Before start transmission between a client and a server you must know a rout to the next link (server entity) of the network chain that handles client's queries / provides broadcasting / relays transmission to other server.

The route in the **DNF** defines via knowlage of the srver's IP adreess and a pipe or pipes established at the server.

### See also:
* [Routing tables](https://github.com/ElbyFross/doloro-networking-framework/wiki/RoutingTable)
* [Instruictions](https://github.com/ElbyFross/doloro-networking-framework/wiki/Instructions)

## Queries
The **DNF** has several way to build a query that will be handled by a server.

Detailed arcticle available by the [link](https://github.com/ElbyFross/doloro-networking-framework/wiki/Query)

## Transmission
The **DNF** implements a client and server loops that automate a core tasks of data exchange between client and server. You part of development is only handling of the query content.

There is a lot of box included handlers those implement following types of transmission: *in, out, broadcast, relay*.

* More about a **server side** transmission [here](https://github.com/ElbyFross/doloro-networking-framework/wiki/Transmission-controllers).
* More about a **client side** transmission [here](https://github.com/ElbyFross/doloro-networking-framework/wiki/TransmissionLine).

# Example
A **DNF** package includes an example client project that considering a different formats of query building and establishing the transmission lines between client and server apps. 

[Source code](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Examples/ExampleClient/Client.cs)

# Links
### Projects
* [ExampleClient](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Examples/ExampleClient/Client.cs)

### See also
* [First AUTH client](https://github.com/ElbyFross/doloro-networking-framework/wiki/First-AUTH-client-app) based on the **AuthorityController** addon