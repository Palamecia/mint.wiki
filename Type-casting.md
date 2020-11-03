Some operators only works with data of the same type[[|Built-in-types]] :
* Operators applied to some [[built in types|Built-in-types]]
* The `:=` [[operator|Arithmetic-operations#copy-assignment]]

When data of different types are passed to those operators, an automatic cast is applied to the right part of the operation. This automatic cast mechanism is only available for [[built in types|Built-in-types]]. On [[user defined types|User-defined-types]] the cast must be done explicitly.

> **Note** : The module [[mint.types]] also provide functions to cast explicitly built-in types.

The following table show the available cast mechanisms :

|  _from / to_  | none | null | boolean | number | string | regex | array | hash | iterator | package | function | library | libobject |
|---------------|------|------|---------|--------|--------|-------|-------|------|----------|---------|----------|---------|-----------|
| **none**      |   |   | &check; |   | &check; | &check; | &check; | &check; | &check; | ? | ? | ? | ? |
| **null**      | ? |   | ? | ? | &check; | ? | ? | ? | ? | ? | ? | ? | ? |
| **boolean**   | ? | ? |   | ? | &check; | ? | ? | ? | ? | ? | ? | ? | ? |
| **number**    | ? | ? | ? |   | &check; | ? | ? | ? | ? | ? | ? | ? | ? |
| **string**    | ? | ? | ? | ? |   | ? | ? | ? | ? | ? | ? | ? | ? |
| **regex**     | ? | ? | ? | ? | &check; |   | ? | ? | ? | ? | ? | ? | ? |
| **array**     | ? | ? | ? | ? | &check; | ? |   | ? | ? | ? | ? | ? | ? |
| **hash**      | ? | ? | ? | ? | &check; | ? | ? |   | ? | ? | ? | ? | ? |
| **iterator**  | ? | ? | ? | ? | &check; | ? | ? | ? |   | ? | ? | ? | ? |
| **package**   | ? | ? | ? | ? | ? | ? | ? | ? | ? |   | ? | ? | ? |
| **function**  | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? |   | ? | ? |
| **library**   | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? |   | ? |
| **libobject** | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? |   |

# Cast from none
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