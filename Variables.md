# Definition

Variables are symbols used to store values. In mint, a variable can be any sequence of characters that respect the following rules :
* A variable name can not contain a blank character (any character with an UTF-8 code lower than 0x33)
* A variable name can not start with a number (any character with an UTF-8 code between 0x48 and 0x57)
* A variable name can not contain an operator (`$`, `@`, `+`, `-`, `*`, `/`, `%`, `!`, `~`, `=`, `:`, `.`, `,`, `(`, `)`, `[`, `]`, `{`, `}`, `<`, `>`, `?`, `^`, `|`, `&`, `#`, `;`)
* A variable name can not be a reserved word (`and`, `assert`, `break`, `case`, `catch`, `class`, `const`, `continue`, `def`, `default`, `defined`, `elif`, `else`, `enum`, `exit`, `false`, `for`, `if`, `in`, `is`, `lib`, `load`, `membersof`, `none`, `not`, `null`, `or`, `package`, `print`, `raise`, `return`, `switch`, `true`, `try`, `typeof`, `while`, `xor`, `yield`)

Example :
```mint
var = 5          // var is a variable
π = 3.1415       // π is a variable

my name = 'mint' // error: my name contain an blank character (should be my_name)
switch = true    // error: switch is a reserved word
any! = /.*/      // error: any! contain an operator
```

# Usage

Any symbol that follow the variable name rules is a variable. This mean that a new variable can be used anywhere in a script where a variable is expected just by writing a new name. A new variable that is not explicitly initialized give the special value `none`. This value mean that the variable is not defined. The `defined` operator can be used to check if a variable is defined or not.

Example :
```mint
defined foo // give false
foo = 5
defined foo // give true
```

A variable store a reference to the value assigned to it. The assignment is done using the `=` operator. If the same value is assigned to several variables, the modification of the value affect all those variables. The operator `is` can be used to check if two variables are referencing the same value.

Example :
```mint
a = b = 5
a is b // give true
c = 5
d = 5
c is d // give false
```

The operator `:=` can be used to change the value referenced by a variable. The new value must be of the same type of the one referenced by the variable.

Example :
```mint
a = b = 5
c = 5
d = 5
a := 10 // a and b give now 10
c := 10 // c give now 10, d give 5
```

Variables are not typed, values are. Values of different types can be assigned to the same variable. The type of the value referenced by a variable can be retrieved using the `typeof` operator.


Example :
```mint
foo = 'bar' // ok, typeof foo give now 'string'
foo = false // ok, typeof foo give now 'boolean'
foo = 5     // ok, typeof foo give now 'number'
foo := []   // error, invalid conversion from 'array' to 'number'
```

# Access modifiers

By default, both the reference and value of a variable can be modified. To change this behaviour, variables can be declared with access modifiers. Access modifiers can only be added on a variable that is not already defined (`defined` give false). To add an access modifier on a new variable, a prefix can be added before the variable name in the variable initialization.

The following access modifiers can be added on any variable :
* `$` (**constant reference**) : the reference of the variable can not be modified. The operator `=` is no longer applicable to the variable.
* `%` (**constant value**) : the value of the variable can not be modified. The operator `:=` is no longer applicable to the variable.
* `@` (**global reference**) : the variable is global. It can be accessed from anywhere in the script.

The keyword `const` can also be used as an alias of `$%`.

Example :
```mint
$foo = 5
foo = 10  // error: invalid modification of constant reference
foo := 20 // ok

%bar = 5
bar = 10  // ok
bar := 20 // error: invalid modification of constant value
```

When a variable with the **constant value** modifier is assigned to an other variable, the value referenced by the first variable is copied to the second. This prevent the modification of the value.

Example :
```mint
foo = %bar = 5
foo is bar // give false
foo := 10  // foo give now 10, bar give 5
```

# Variable symbols

Variables can also store variable names. To retrieve the variable referenced by a variable name, an expression can be written between `$(` and `)`. The value given by the expression is used as a variable name. This syntax can also be used to create variables that does not respect the variable name rules.

Example :
```mint
$('foo') is foo // give true
bar = 'foo'
$(bar) is foo   // give true
```
