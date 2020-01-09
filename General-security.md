# Remarks
A static class that contains an API for work with the Pipes Provider security features.

* Located at the `PipesProvider.Security` namespace.

### Features
+ Provides high level API for handling **LSA** policy.
+ Provides high level API for handling users impersonation at **WINNT** remote devices.
+ Provides high level API for configuring **pipes' security**.

## LogonConfig
A metadata container that stores a data demands for logon process at a remote device.

## SecurityLevel
An enum that defines requirements for connection establishing.

### Options
* **Anonymous** (2)
   * Not demands logon.
   * Demands a Guest user on a server device.
   * Demands allownce to a network access via a **Guest** accounts.
* **RemoteLogon** (4)
   * Demands authentication via a one of profiles on a server.
* **Local** (8)
   * A pipe will be available only at the local machine.
* **Administrator** (16)
    * An access to a pipe will provided only for administrators. By default allowed via remote authentication.
* **Internal** (32)
    * A pipe will controlled only by a server application and system. Any external connection will be blocked.

# Example

#### C#
```
```

# Links
### Projects

### Related pages