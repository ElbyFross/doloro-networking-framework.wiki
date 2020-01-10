# Remarks
A base user's entity implemented by the **Authority Controller** addon.

* Located at the `AuthorityController.Data.Personal` namespace.
* Implements core data required to impersonating user into the web apps ecosystem.
* Without overriding creates a `DNFAuthControl.user` table in case with some SQL server connected via the `UniformDataOperator`framework using the `SqlOperatorHandler.Active` property. Follow the [Overriding a table descriptor](https://github.com/ElbyFross/uniform-data-operator/wiki/Overriding-a-table-descriptor) article to set your personalized table.

# Links
### Projects
* An extended [User](https://github.com/ElbyFross/datum-point/blob/master/Core/THB%20Data%20Types/Personality/User.cs) class from the [Datum Point](https://github.com/ElbyFross/datum-point)

### Realted pages
* [SqlOperatorHandler](https://github.com/ElbyFross/uniform-data-operator/wiki/SqlOperatorHandler)
* [Overriding a table descriptor](https://github.com/ElbyFross/uniform-data-operator/wiki/Overriding-a-table-descriptor)
