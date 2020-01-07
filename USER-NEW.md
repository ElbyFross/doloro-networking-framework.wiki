# Remarks
An `IQueryHandler` that creates a new user.

* Located at the `AuthorityController.Queries` namespace into the `USER_NEW` class.
* Stores the profile in a local file system via the `API.LocalUsers"`.
* Stores the profile on an **SQL** server in case if `"UniformDataOperator.Sql.SqlOperatorHandler.Active` not null.

# Example
The following example creates a new user by sanding a query to the [SessionProvider]() server.

#### C#
```
```

# Related links
### Projects
### Related pages
* [SessionProvider server]()
* [QueryContriner]()
* [TransmissionLine]()
* [LocalUsers]()
* [SqlOperatorHandler]()