# Key points
Purposes of a server app can be different and not set in stone. The **DNF** provides a several server implementations for covering base purposes.

* The server in the **DNF** ecosystem is not a physical machine. It's just a thread that implements a server loop logic.
* The normal case when your server instance has a sub-servers. **Example:** The server can has broadcast sub-server that shares guest tokens to connected clients. The same server can has a few sub-servers that implements a several lines for handling queries.
* The server must be derived from the [BaseServer](https://github.com/ElbyFross/doloro-networking-framework/wiki/BaseServer) or from inherited one.

# API overview

# Examples

# Links