# Remarks
The container that contains a properties that will be used during generation of secret keys and hashes computing for increasing of entropy.

* Available via a `Config` isntance by the `Salt` property. Generates a XML serialized salt container at the `Config.DIRECTORY\Config.Active.PasswordSaltFileName` diretory in case if not found.

## Members
|Member | Description|
| :---: | --- |
| key | An unique binary salt key that will be used into secure algorithms. |
| validationStamp | A stamp that provides confirmation that salt is valid. Computed during the key generation and contains a hashed view of a certain value. In case if during salt validation the stamp from the same value will be different the salt is invalid. |

## Password management
The queries like `USER NEW`, `USER LOGON`, `USER UPDATE PASSWORD` use a salt to get a hashed password that will be stored at a server or local file system. 

Be sure that the XML serialized `SaltContainer` at the server device has a reserve copy. A different salt will generate a different password summs and already created users will be unable to get access to their profiles.

# Examples
## Getting a hashed password
You can't store passwords in open format. Every password must be converted to a hash-sum before storing at a server to prevent the data leak.

The following example shows how to generate a such hash-sum by using the `SaltContainer`.
#### C#
```
string openPassword = "SomePassword!1234";
byte[] hashedPassword = SaltContainer.GetHashedPassword(
                            openPassword, Config.Active.Salt);
```

# Links
### Related pages
#### Queires
* [USER NEW](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-NEW)
* [USER LOGON](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-LOGON)
* [USER UPDATE PASSWORD](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-UPDATE-PASSWORD)
#### Articles
* [Config](https://github.com/ElbyFross/doloro-networking-framework/wiki/AC-Config)