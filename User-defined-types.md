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

Classes describe a list of member [[symbols|Variables]] that will be associated with each instance of the class. Each member have a [[visibility|User defined types#Members visibility]] and a [[value|User defined types#Members value]]. A class definition is introduced by the `class` keyword followed by a name corresponding to the type name. The `:` operator can be optionally added to introduce a list of [[base classes|User defined types#Inheritance]]. The definition open a bloc of members definitions.

Example :
```mint
class MyClass {
}
```

## Members visibility

Members visibility modifiers can be added next to [[access modifiers|Variables#access-modifiers]]. They change the accessibility of the member depending on the [[context|Function-definition#context]]. By default, each member can be accessed from anywhere.

The following visibility modifiers can by added on any member :

* `+` (**public**) : the member can be accessed from anywhere. This is the default.
* `#` (**protected**) : the member can only be accessed from inside the class or from a [[derived class|User defined types#Inheritance]].
* `-` (**private**) : the member can only be accessed from inside the class.
* `~` (**package**) : the member can only be accessed from the same [[package|Built-in-types#package]].

Example :
```mint
class MyClass {
    publicMember
    + otherPublicMember
    + const constPublicMember
    # protectedMember
    - privateMember
    ~ packageMember
    - @privateGlobalMember
}
```

> **Note** : Members with a global access modifier initialized to [[none|Built-in-types#none]] have a special behaviour. They can be accessed from anywhere regardless to the visibility modifier used until its value is initialized.

## Members value

## Constructor and destructor

## Operator overloading

## Inheritance

# Instantiation
