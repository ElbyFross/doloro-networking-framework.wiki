# Remarks
By default the **DNF** implements a **RSA** for asymmetric encryption and **AES** for symmetric encryption.

The framework allows you to implement new `IEncryptionOperator` that handles other algorithm.

# Example
## Implementation
1. Create a new class.
2. Derive if from the `PipesProvider.Security.Encryption.Operators.IEncryptionOperator` interface and implement its members.
3. You awesome!

The description for all members provided in the [source](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Core/PipesProvider/Security/Encryption/Operators/IEncryptionOperator.cs) or int the local Documentation.

Look at the alreade implemeted operators: [RSA](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Core/PipesProvider/Security/Encryption/Operators/RSAEncryptionOperator.cs), [AES](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Core/PipesProvider/Security/Encryption/Operators/AESEncryptionOperator.cs).

## Applying to the handlers