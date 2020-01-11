# Remarks
An `IQueryHandler` that change a rights forbided to the token\user

* Located at the `AuthorityController.Queries` namespace into the `SET_TOKEN_RIGHTS` class.
*A requester's rank must be higher than the rank of user that will updated.

By default requires following rights from a requester:
* `>rank=5` (admin or superadmin)

Demanded rights could be modified via the [Config](https://github.com/ElbyFross/doloro-networking-framework/wiki/AC-Config) by change the `QUERY_SetTokenRights_RIGHTS`'s value.

## Qyery's parts
The query must contains all the listed parameters.

| Keyword | Description |
| --- | --- |
| set | Null |
| targetToken | A token that will receive new rights. |
| rights | The string with a right codes diveded by the `+` symbol. **Example:** passMgmt+banhammer+post |
| token | A guest token provided to a client app. |
| guid | An unique GUID of the query. |

## Query results
In case if banned success the returns `success` message using the `UniformServer.BaseServer.SendAnswerViaPP`.

| Error | Message |
| --- | --- |
| Target token not found | "ERROR 404: Target token not registred" |
| Token not valid | "ERROR 401: Invalid token" |
| Invalid SQL query | "ERROR SQL SERVER: `DATAILS`", where `DATAILS` is an asnwer of the SQL server. |
| Target user has undefined rank | "ERROR 401: User rank not defined" |
| Not enough rights | "ERROR 401: Unauthorized" |

# Example

#### C# 
```

```

* Where `TOKEN` is an unique session token provided to an app\user by the `SessionProvider` server or by some custom equivalent.
* Where the `SERVER_IP` is an ip adress or the name of the computer into a local network.
* Where the `PIPE_NAME` is a name of the named pipe started on the server.

# Related links
### Projects
* [UDO Tests](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Tests/ACTests/Tests/UDO.cs) from the [ACTests](https://github.com/ElbyFross/doloro-networking-framework/tree/master/Tests/ACTests). Look at the `UserSetPassword` method.
* [Queries Tests](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Tests/ACTests/Tests/Queries.cs) from the [ACTests](https://github.com/ElbyFross/doloro-networking-framework/tree/master/Tests/ACTests). Look at the `SetTokenRights_HasRights`, `SetTokenRights_NoRights` methods.

### Related pages
* [SessionProvider server](https://github.com/ElbyFross/doloro-networking-framework/wiki/SessionProvider)
* [Tokens API](https://github.com/ElbyFross/doloro-networking-framework/wiki/AC-Tokens)
* [Authority session](https://github.com/ElbyFross/doloro-networking-framework/wiki/AC-Session)
* [Query](https://github.com/ElbyFross/doloro-networking-framework/wiki/Query)
* [TransmissionLine](https://github.com/ElbyFross/doloro-networking-framework/wiki/TransmissionLine)
* [Instructions](https://github.com/ElbyFross/doloro-networking-framework/wiki/Instructions)
* [SqlOperatorHandler](https://github.com/ElbyFross/uniform-data-operator/wiki/SqlOperatorHandler)
* [User](https://github.com/ElbyFross/doloro-networking-framework/wiki/AC-User)
* [Config](https://github.com/ElbyFross/doloro-networking-framework/wiki/AC-Config)