# Remarks

* For success transmission every link in a network chain must supports the same `IEnryptionOperator` that used during query encryption. 
* A client must add `pk` property to the query that contains a client's asymmetric public key. Only in that case server will be able to encrypt an answer. In other case answer will sent back without content encryption.

# IEnryptionOperator
An interface that implements API for handling encryption algorithms and integration them to the **DNF** ecosystem.

Operators can be two types that defines the using model and algorithm group.

| Type | Case of using | Example |
| :---: | --- | --- |
| Symmetric | Using for encrypting a huge content data shared by using a [Query](https://github.com/ElbyFross/doloro-networking-framework/wiki/Query) container. | The `Query.Content` property stores a binary array that can be encrypted by such operator. Until decryption `Query.ListedContent` property will no accessible. |
| Asymmetric | Using to encrypt a small secret data in a `Query` container. | The `Query.EncryptionInfo` stores the symmetric key encrypted by a public asymmetric key of a target device. | 

# In-box encryption operators
The **DNF** has several implemented algorithms shared with a package.

| Class | Algorithm | Type | Namespace | Source |
| :---: | :---: | :---: | :---: | :---: | 
| `AESEncriptionOperator` | [AES](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) | Symmetric | `PipesProvider.Security.Encryption.Operators` | [link](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Core/PipesProvider/Security/Encryption/Operators/AESEncryptionOperator.cs) | 
| `RSAEncriptionOperator` | [RSA](https://en.wikipedia.org/wiki/RSA_(cryptosystem)) | Asymmetric | `PipesProvider.Security.Encryption.Operators` | [link](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Core/PipesProvider/Security/Encryption/Operators/RSAEncryptionOperator.cs) | 

# Encryption configuration
## Client side

## Server side


# Links
### Related pages
* [Custom transmission encryptor](https://github.com/ElbyFross/doloro-networking-framework/wiki/Custom-transmission-encryptor)