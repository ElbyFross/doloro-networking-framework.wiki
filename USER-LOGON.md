# Remarks
An `IQueryHandler` that logons by user's entry params.

* Located at the `AuthorityController.Queries` namespace into the `USER_LOGON` class.
* Stores the profile in a local file system via the `API.LocalUsers`.
* Stores the profile on an **SQL** server in case if `UniformDataOperator.Sql.SqlOperatorHandler.Active` isn't null.

## Query results
In case of success returns:
* A session token for the user. 
* An expire time for the token.
* A list of rights provided to the user.

In case of fail returns an error message available by the `ANSWER.First.PropertyValueString`. Where the `ANSWER` is a `Query` received by the query handler.


# Examples
## Manual

#### C#
```
```

## Query processor

#### C#
```
```