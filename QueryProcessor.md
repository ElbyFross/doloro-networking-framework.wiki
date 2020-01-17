# Remarks
An abstract class that provides a base methods\fields\properties those allow to standardize and control queries processing.

The main task of such processors is encapsulation of the complex pipelines of the query handling. Recommend to development in case if query has sub-tasks that can be automated.

* Located at the `UniformQueries.Executable` namespace.

## AuthQueryProcessor
Provides API situated for handling authentication queries.

* Located at the `UniformQueries.Executable.Security` namespace.

# Examples
Check the following articles:
* [USER LOGON](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-LOGON)
* [GET GUEST TOKEN](https://github.com/ElbyFross/doloro-networking-framework/wiki/GET-GUEST-TOKEN)

The listed queries have implemented `AuthQueryProcessor`.