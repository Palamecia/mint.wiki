User defined types are custom types that can be described. They allow to describe custom values, data structures and behaviours. There is two kind of user defined types :
* [[Enumerations|User defined types#Enumerations]]
* [[Classes|User defined types#Classes]]

Once defined, those types can be used like others [[built-in types|Built in types]].

# Enumerations

The enumerations are the most simple type definitions. They only provide a list of [[global constant values|Variables#access-modifiers]]. The definition of an enumeration is introduced by the `enum` keyword followed by a name corresponding to the type name. The definition open a bloc of constants definitions.

Example :
```mint
enum MyEnum {
}
```

The constants are defined in the bloc with a list of [[symbol names|Variables]]. The `=` operator can follow the name to set the value of the constant. The value must be a [[number|Built-in-types#number]]. If no value is given, a value is automatically setted by adding one to the previous value inserted. If no previous value was inserted, `0` is used.

Example :
```mint
enum MyEnum {
    first       // give 0
    second = 5  // give 5
    third       // give 6
}
```

> **Note** : the `is` [[operator|Arithmetic-operations#comparison-operators]] can be used to check if the value of a variable is a constant of an enumeration.

# Classes

# Instantiation
