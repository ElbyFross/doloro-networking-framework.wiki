# Remarks
An API for work with security tokens.
* Located at the `AuthorityController.API` namespace.
* Implements features for rights check
* Implements features to composing the tokens to the binary query format.

## Rights special symbols
When you defines some required rights you could to define a simple conditions.

| Symbol | Description | Example |
| :---: | :---: | :---: |
| **!** | Not allowed right | `!guest` |
| **<** | Provided right value must be less then the defined | `<rank=5` |
| **>** | Provided right value must be greather then the defined | `>rank=3` |

## Rank codes
The framework defines and recommend to use the following ranks model.

| Value | Role | Description |
| :---: | :---: | :---: |
| 0 | guest | Has only base gust rights. | 
| 1 | user | A user that has access to all common features.|
| 2 | privileged user | A user that has an access to prime features. |
| 4 | moderator | A user that could to manage content and base rights of users with a lower rank. |
| 8 | admin | An user that has a moder rights plus could to manage user ranks. |
| 16 | superadmin | A main administrator that could to manage other admins. |

A rank for user defined via the provided `right code` in format `rank=VALUE`. **Example:** The `rank=4` is moderator.

## Is a token has enough rigths?
A common task is checking if a token has enough rights for some operation. That API implements `IsHasEnoughRigths` handler that simplify such check.

The following example providex sample code that checks if the rights provided for the token is enough relative to requested ones.
#### C#
```
public string[] REQUIRED_RIGHTS = new string[] {">rank=5" };

public void Execute(object sender, Query query)
{
    // Getting a token from the query.
    query.TryGetParamValue("token", out QueryPart token);

    if (!API.Tokens.IsHasEnoughRigths(
        token.PropertyValueString,
        out Data.Temporal.TokenInfo tokenInfo,
        out string error,
        REQUIRED_RIGHTS))
    {
        // Informing a client about occured error.
        UniformServer.BaseServer.SendAnswerViaPP(error, query);
        return;
    }

    // Token has enough rights.
    // Handle query here.
}
```

# Links 
### Relatred pages
#### Queries:
* [USER LOGON](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-LOGON) 
* [USER LOGOFF](https://github.com/ElbyFross/doloro-networking-framework/wiki/USER-LOGOFF) 
* [SET TOKEN RIGHTS](https://github.com/ElbyFross/doloro-networking-framework/wiki/SET-TOKEN-RIGHTS)
* [GET GUEST TOKEN](https://github.com/ElbyFross/doloro-networking-framework/wiki/GET-GUEST-TOKEN) 
#### Articles:
* [Authority session](https://github.com/ElbyFross/doloro-networking-framework/wiki/AC-Session)