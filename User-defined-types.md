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

Each member of a class have a value. The `=` operator can follow the member name to initialize this value. If no value is given, the [[none|Built-in-types#none]] value is used.

Example :
```mint
class MyClass {
    member1 = 0
    member2 = 'text'
    member3 = false
}
```

The member definition block has no [[context|Function-definition#context]]. Therefore, no variable or user defined type can be used to initialize a member. The [[null|Built-in-types#null]] value can then be used as a place holder before the initialisation of the member in the [[constructor|User defined types#Constructor and destructor]].

> **Note** : it is recommended to use the [[null|Built-in-types#null]] value for members that will be initialized later like in a [[constructor|User defined types#Constructor and destructor]] or in an update method and the [[none|Built-in-types#none]] value for optional members like callbacks or handlers.

### Values from built-in type

Any [[built-in type|Built-in-types]] can be used as member value. However, as the member definition block has no [[context|Function-definition#context]], some special condition apply to some types.

* The [[array|Built-in-types#array]] and [[hash|Built-in-types#hash]] values can only be empty. Values can be added in the [[constructor|User defined types#Constructor and destructor]]. Members using the [[iterator|Built-in-types#iterator]] type must also be initialized in the [[constructor|User defined types#Constructor and destructor]].
* Members using the [[package|Built-in-types#package]] type must be initialized in the [[constructor|User defined types#Constructor and destructor]] because no package is accessible in the member definition block.
* Members using the [[function|Built-in-types#function]] type can not use the [[capture parameter list|Function-definition#Capture-parameter-list]] mechanism. If a capture list must be used, the member must be initialized in the [[constructor|User defined types#Constructor and destructor]]. The [[call parameter list|Function-definition#Call-parameter-list]] can not use [[variables|Variables]] for parameters default value.
* Members using the [[library|Built-in-types#library]] type can not use [[variables|Variables]] for the library path. Members using the [[libobject|Built-in-types#libobject]] type must be initialized in the [[constructor|User defined types#Constructor and destructor]] because no library is accessible in the member definition block.

### User defined member types

Classes can also contains other user defined types as [[global|Variables#access-modifiers]] members. Those types can use the [[visibility|User-defined-types#Members visibility]] mechanism and are introduced by the corresponding keyword.

Example :
```mint
class MyClass {
    enum MyEnum {
    }

    class MyChildClass {
    }

    - class MyPrivateClass {
    }
}
```

### Methods

Members using the [[function|Built-in-types#function]] type are called methods. Non [[global|Variables#access-modifiers]] methods must have at least one parameter. This first parameter will be used to store the object [[instance|User-defined-types#Instantiation]].

> **Note** : by convention, the first parameter of a method is named `self`, but any name can be used.

As a [[function|Built-in-types#function]] value can have several associated blocks, the `+=` operator can be used to add a bloc to a function member.

Example :
```mint
class MyClass {
    method = def (self) {}
    method += def (self, value) {}
}
```

The `def` keyword can also be placed before the member name to create a method. In this case, the method will be automatically created or extended.

Example :
```mint
class MyClass {
    def method(self) {}
    def method(self, value) {}
}
```

## Constructor and destructor

Classes can have two special members `new` and `delete`.

The `new` member is called constructor. When a new [[instance|User defined types#Instantiation]] of the class is created, this member is [[called|Arithmetic-operations#function-call]]. The returned value is then used as the new instance.

The call parameter list of the constructor starts with the instance of the object being created. This instance is only initialized with the values associated to the class members. Additional parameters can follow and must then be passed when the class is [[instantiated|User defined types#Instantiation]].

Example :
```mint
class MyClass {
    def new(self, value) {
        self.value = value
        return self
    }

    - value = null
}
```

> **Note** : if the constructor is not defined, the class instantiation gives an object only initialized with the values associated to the class members. 

The `delete` member is called constructor. When an instance is [[destroyed|Introduction#garbage-collector]], this member is [[called|Arithmetic-operations#function-call]]. The returned value is ignored.

The destructor can take only one parameter corresponding to the instance of the object being destroyed. Some final operations can then be processed on the object.

Example :
```mint
class MyClass {
    def new(self) {
        if MyClass.user is null {
            MyClass.user = self
            return self
        }
    }

    def delete(self) {
        if MyClass.user is self {
            MyClass.user = null
        }
    }

    - @user = null
}
```

## Operator overloading

Some [[operators|Arithmetic-operations]] can be overloaded by a class. To override the default behaviour of an operator, a special member can be added. Those members are introduced by the `def` keyword followed by the name of the operator to overload. They use a call parameter list with an amount of parameters depending on the overloaded operator.

Example :
```mint
def MyClass {
    def +(self) {}
    def +(self, value) {}

    def [](self, key) {}
    def []=(self, key, value) {}

    def ()(self, a, b, c) {}
}
```

## Inheritance

# Instantiation
