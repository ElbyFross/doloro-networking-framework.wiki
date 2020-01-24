# Remarks

* All encryption operators should be located at the `PipesProvider.Security.Encryption.Operators` namespace.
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

| Class | Algorithm | Type | Source |
| :---: | :---: | :---: | :---: | 
| `AESEncriptionOperator` | [AES](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) | Symmetric | [link](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Core/PipesProvider/Security/Encryption/Operators/AESEncryptionOperator.cs) | 
| `RSAEncriptionOperator` | [RSA](https://en.wikipedia.org/wiki/RSA_(cryptosystem)) | Asymmetric | [link](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Core/PipesProvider/Security/Encryption/Operators/RSAEncryptionOperator.cs) | 

# Encryption configuration
For establishing an encrypted transmission between server and clients apps at the both sides must be correctly configured.

## Client side
At the client side encryption defining via the [routing tables'](https://github.com/ElbyFross/doloro-networking-framework/wiki/RoutingTable) instructions. Each instuction impersonates a connection between client and server, and contains a data about public asymmetric key received from the server. **See also:** [Instructions](https://github.com/ElbyFross/doloro-networking-framework/wiki/Instructions).

### Routing table configuration
In the routing table you must define what encryption operators will be used at the both side.

#### XML
```
<RoutingTable xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <intructions>
    <Instruction xsi:type="RelayInstruction">
```
Here must be other properties of the `Instruction`. Skipped because it not important in that tutorial.
```
      <encryption>true</encryption>
      <asEncMarker>rsa</asEncMarker>
      <sEncMarker>aes</sEncMarker>
    </Instruction>
  </intructions>
</RoutingTable>
```

In that example `rsa` defined as an **asymmetric** encryption operator at the `asEncMarker` member.
The `aes` defined as an **symmetric** encryption operator at the `sEncMarker` member.

### Self public key configuration
For receiving encrypted answers from the server a client app must share a public key with a query in the `pk` property.

#### C#
```
new Query(
   new QueryPart("pk", ENCRYPTION_OPERATOR.SharableData),
   // Your query parts here.
   );
```
* Where the `ENCRYPTION_OPERATOR` is the target **asymmetric** encryption operator.

> Note that default handler for an out transmission not requires manual defining of the `pk` property. It will be added automatically before sending a query to the server.

## Server side
The server can support only single active **asymmetric** encription operator. 
* Current active asymmetric operator can be accessed by using the `PipesProvider.Security.Encryption.EnctyptionOperatorsHandler.AsymmetricEO` property.
* By default using the `RSAEncryptionOperator`.
* A symmetric encryption operator that will used for contect encryption defines by received `Query` instance with a `RECEIVED_QUERY.EncryptionMeta.contentEncrytpionOperatorCode` field's value.

### App configuration
You can force using a custom operator by defining at the app arguments a `aeo=OPERATOR_CODE` argument, where `OPERATOR_CODE` is a value that defines by an operator's `Code` property.

**Example:** The following code defines that server will use `RSAEncriptionOperator` during asymmetric operations. `SERVER_APP_PATH\SessionProvider.exe aeo=rsa`.
* Where the `SERVER_APP_PATH` is a full path to the server app.

### In-app configuration
The second way it's manual definition of the operator at the `PipesProvider.Security.Encryption.EnctyptionOperatorsHandler.AsymmetricEO` property.

# Encryption logic chain
The following article considers the logical chain for encryption with in-box handlers on example of duplex (*client->server->client*) query.

1. **Client:** Query building.
2. **Client:** Openning transmission line to a server. Openning a line for delayed answer.
3. **Client:** Query enqueue to the line handler.
4. **Client:** Waiting connection.
5. **Server:** Client connected.
6. **Client:** `HandlerOutputTransmisssionAsync` executing.
7. **Client:** Line configuration for certain query.
8. **Client:** Query encryption in case if requested by the `Query` and routing [instruction]() params. Adding `pk` parameter in case if not added yet.
9. **Client:** Waiting for stream reader form the server side.
10. **Server:** Executing `ClientToServer` DNS handler.
11. **Server:** Receiving the query from client.
12. **Server:** Query execution.
13. **Server:** Requesting answewr send via the `SendAnswerViaPP` API method.
14. **Server:** Encryption
    1. Looking at public key shared with the query. 
    2. Trying to apply it to the copy of local `EncryptionAO`. 
    3. Encrypts query's content with a symmetric operator instantiated with a `contentEncrytpionOperatorCode` from the query's `EncryptionInfo`.
    4. Encrypting the symmetric operator's key with a client's public assymetric key and put the result to a `query.EncryptionMeta.encryptedSymmetricKey` field.
15. **Server:** Opening transmission line with to client. Sending answer in `Query` format as soon as connected.
16. **Client:** Receiving the answer query in binary format.
17. **Client:** Decrypting the query with a local asymmetric encryption operator.
18. **Client:** Handling the answer.

# Links
### See also
* [Custom transmission encryptor](https://github.com/ElbyFross/doloro-networking-framework/wiki/Custom-transmission-encryptor)

### Related pages
* [Routing tables](https://github.com/ElbyFross/doloro-networking-framework/wiki/RoutingTable)
* [Instructions](https://github.com/ElbyFross/doloro-networking-framework/wiki/Instructions)