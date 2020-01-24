# Remarks
A data container that represents a query entity. 

* Implemets an API to handle data. 
* Holds encryption metadata.
* Defines base settings of query management with possible handlers.
* Implements API to converting data to the binary format and back.

# Example
## Object query
In the following example created a sample query.

#### C#
```
Query query = new Query(
    true,
    new QueryPart("param1", value1),
    new QueryPart("param2",),
    new QueryPart("param3", value2));
```
* Where `param1`, `param2`, `param3` is a names of the query params.
* The `param2` has no value.
* The `true` param enabling encryption in case if possible and allowed by the routing instruction. The `false` value will force disabling of encryption for the query no matter if it configurated for the line. That's an optional parameter.

## String query
The following example shows a string-like query.


#### C#
```
string.Format("param1=value1{0}param2{0}param3=value2", UniformQueries.API.SPLITTING_SYMBOL)
```

* Where `param1`, `param2`, `param3` is a names of the query params.
* The `param2` has no value.
* `UniformQueries.API.SPLITTING_SYMBOL` is a symbol defined by API as a special symbol from parts splitting. Is a `&` by default.

# Links 
### Related pages
* [API](https://github.com/ElbyFross/doloro-networking-framework/wiki/UniformQueries-API)
* [Instructions](https://github.com/ElbyFross/doloro-networking-framework/wiki/Instructions)
* [Encryption](https://github.com/ElbyFross/doloro-networking-framework/wiki/Encryption)