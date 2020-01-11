# Remarks
A core object that contains configuration proerties that defines core params of the **AuthorityController** services.

#### Core definitions
+ Implements the **Singleton** pattern. You can get a current loaded `Config` data via the `AuthorityController.Data.Application.Config.Active` property. In case if data not loaded the will look for it by the defined path.
+ By default storing by the `APP_FOLDER\resources\ac\" directory with a `.config` file name.
+ Stores serialized copy to the filesystem as soon as called `Active` property in case if the copy not found. 
+ Provides a salt container that uses during password hashing operations. Available via the `Salt` property.

#### Members overview
* Defines validation params for `login` values during execution of related queries.
* Defines validation params for `password` values during execution of related queries.
* Defines params of the salt generation.
* Defines regex patterns.
* Defines default users rights.
* Defines required rights for executing of some queries.

## Data update
In case of chage the data via an app call the following string to update the stored data: `AuthorityController.Data.Handler.SaveAs<Config>(Config.Active, Config.DIRECTORY, Config.CONFIG_FILE_NAME);`.

In case of manual changes of the XML file set the `Active` property to null and call it again to reload the data.

# Links
### Related pages
* [SaltContainer](https://github.com/ElbyFross/doloro-networking-framework/wiki/AC-Salt-container)


