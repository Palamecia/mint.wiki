Some operators only works with data of the same type[[|Built-in-types]] :
* Operators applied to some [[built in types|Built-in-types]]
* The `:=` [[operator|Arithmetic-operations#copy-assignment]]

When data of different types are passed to those operators, an automatic cast is applied to the right part of the operation. This automatic cast mechanism is only available for [[built in types|Built-in-types]]. On [[user defined types|User-defined-types]] the cast must be done explicitly.

> **Note** : The module [[mint.types]] also provide functions to cast explicitly built-in types.

The following table show the available cast mechanisms :

|  _from / to_  | none | null | boolean | number | string | regex | array | hash | iterator | package | function | library | libobject |
|---------------|------|------|---------|--------|--------|-------|-------|------|----------|---------|----------|---------|-----------|
| **none**      |      |      | &check; |        | &check; | &check; | &check; | &check; | &check; | ? | ? | ? | ? |
| **null**      |      |      | &check; |        | &check; | &check; | &check; | &check; | &check; | ? | ? | ? | ? |
| **boolean**   |      |      |         | &check; | &check; | &check; | &check; | &check; | &check; | ? | ? | ? | ? |
| **number**    |      |      | &check; |        | &check; | &check; | &check; | &check; | &check; | ? | ? | ? | ? |
| **string**    |      |      | &check; | &check; |       | &check; | &check; | &check; | &check; | ? | ? | ? | ? |
| **regex**     |      |      | ? | ? | &check; |   | ? | ? | ? | ? | ? | ? | ? |
| **array**     |      |      | ? | ? | &check; | ? |   | ? | ? | ? | ? | ? | ? |
| **hash**      |      |      | ? | ? | &check; | ? | ? |   | ? | ? | ? | ? | ? |
| **iterator**  |      |      | ? | ? | &check; | ? | ? | ? |   | ? | ? | ? | ? |
| **package**   |      |      | ? | ? | ? | ? | ? | ? | ? |   | ? | ? | ? |
| **function**  |      |      | ? | ? | ? | ? | ? | ? | ? | ? |   | ? | ? |
| **library**   |      |      | ? | ? | ? | ? | ? | ? | ? | ? | ? |   | ? |
| **libobject** |      |      | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? |   |

# Cast from none

* **boolean** : create a boolean initialized to `false`
* **string** : create an empty string
* **regex** : create an empty regex
* **array** : create an empty array
* **hash** : create an empty hash
* **iterator** : create an empty iterator

# Cast from null
# Cast from boolean
# Cast from number
# Cast from string
# Cast from regex
# Cast from array
# Cast from hash
# Cast from iterator
# Cast from package
# Cast from function
# Cast from library
# Cast from libobject