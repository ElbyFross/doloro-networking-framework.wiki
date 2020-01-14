# Remarks
A base ban information entity implemented by the **Authority Controller** addon.

* Located at the `AuthorityController.Data.Personal` namespace.
* Implements core data required to declare a ban for an user into the web apps ecosystem.
* Without overriding creates a `DNFAuthControl.bans` table in case with some SQL server connected via the * `UniformDataOperator` framework using the `SqlOperatorHandler.Active` property. Follow the [Overriding a table descriptor](https://github.com/ElbyFross/uniform-data-operator/wiki/Overriding-a-table-descriptor) article to set your personalized table.

## Conception
Any social service has a lot of features where user can be offensive. In that case the user must be restricted from those features for temporary or permanent period. 

The `BanInformation` allows to define that period and select what a rights will be banned.

Note that you by yourself define what a rights codes will be used into your app and then making the restriction model that defines user's access. Some of plugins could has a hard coded rights codes (**Example:** `logon` rights code required int the [USER LOGON](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-LOGON) query). 

# Links
### Projects
* An extended [BanInformation](https://github.com/ElbyFross/datum-point/blob/master/Core/THB%20Data%20Types/Personality/BanInformation.cs) class from the [Datum Point](https://github.com/ElbyFross/datum-point)

### Realted pages
* [SqlOperatorHandler](https://github.com/ElbyFross/uniform-data-operator/wiki/SqlOperatorHandler)
* [Overriding a table descriptor](https://github.com/ElbyFross/uniform-data-operator/wiki/Overriding-a-table-descriptor)
