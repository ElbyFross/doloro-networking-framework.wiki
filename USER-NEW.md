# Remarks
An `IQueryHandler` that creates a new user.

* Located at the `AuthorityController.Queries` namespace into the `USER_NEW` class.
* Stores the profile in a local file system via the `API.LocalUsers`.
* Stores the profile on an **SQL** server in case if `UniformDataOperator.Sql.SqlOperatorHandler.Active` isn't null.

# Example
The following example creates a new user by sanding a query to the [SessionProvider]() server.

#### C#
```
```

# Related links
### Projects
### Related pages
* [SessionProvider server](https://github.com/ElbyFross/doloro-networking-framework/wiki/SessionProvider )
* [QueryContriner](https://github.com/ElbyFross/doloro-networking-framework/wiki/QueryContriner)
* [TransmissionLine](https://github.com/ElbyFross/doloro-networking-framework/wiki/TransmissionLine)
* [LocalUsers](https://github.com/ElbyFross/doloro-networking-framework/wiki/AC-LocalUsers)
* [SqlOperatorHandler](https://github.com/ElbyFross/uniform-data-operator/wiki/SqlOperatorHandler)