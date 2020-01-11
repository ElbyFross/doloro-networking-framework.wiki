# Remarks
An API that provides operation with authority data stored on a local machine out of `UniformDataOperator` storage.

* Implements an API for users search at the local filesystem.
* Implements an **SET** \ **UPDATE** \ **REMOVE** API for managing of local profiles.
* Manages the user loaded to the RAM.
* Handles events invoke.

## Case of using
Suitable only for small local applications or standalone terminal applications without connection to the network that simulates all network ecosystem at the local machine.

Otherwise we stronly recoomend to use the full compatible [UniformDataOperator](https://github.com/ElbyFross/uniform-data-operator) features like an [SqlOperatorHandler](https://github.com/ElbyFross/uniform-data-operator/wiki/SqlOperatorHandler).

# Links
### Projects
* A [data tests](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Tests/ACTests/Tests/Data.cs) from the [ACTests](https://github.com/ElbyFross/doloro-networking-framework/tree/master/Tests/ACTests). Look at the `UserProfileValidation` and the `UsersPoolStressTest` methods.

### Related pages
* [SqlOperatorHandler](https://github.com/ElbyFross/uniform-data-operator/wiki/SqlOperatorHandler)
* [USER LOGON](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-LOGON) query