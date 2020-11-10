Control structures allow to execute some parts of the script differently depending on some conditions. Mint use 4 kind of control structures :
* The **conditional** control structures allow to execute some part of a script or another depending on some conditions
* The **loop** control structures allow to repeat some part of a scrip depending on some conditions
* The **print** control structures allow to execute some part of a script and send the result to an object
* The **exception handling** control structures allow to execute some part of a script to handle errors

# Conditional control structures

## The if statement

The if statement allow to execute a part of the script only when a condition became true. It is introduced by the `if` keyword followed by an expression. The statement open a bloc of script that is executed if the expression give `true`.

The if statement can use two kind of expression :
* a simple expression : in this case, the result of the expression is [[cast|Type casting]] to [[boolean|Built-in types#boolean]]
* a in expression : in this case, the left part of the expression is passed to the `in` method of the object of the right part and the result is [[cast|Type casting]] to [[boolean|Built-in types#boolean]] 

> **Note** : if the object on the right part of the expression of a in expression does not overload the in method, the object is [[cast|Type casting]] to [[iterator|Built-in types#iterator]] to use iterator's method implementation. The method can also return an iterator. In this case, the iterator's in method implementation of the returned object is also used.

Example :
```mint
if value > 10 {
    // script to be executed when value > 10
}

if 'e' in str {
    // script to be executed when str contains 'e'
}

if 5 not in values {
    // script to be executed when values does not contains 5
}
```

An if statement can be immediately followed by an elif statement. It allow to execute a part of the script only when the condition is false and an other condition became true. It is introduced by the `elif` keyword followed by an expression. The statement open a bloc of script that is executed if the expression give `true`. An elif statement can also be followed by other elif statements.

Example :
```mint
if value > 10 {
    // script to be executed when value > 10
} elif threshold < 10 {
    // script to be executed when value <= 10 and threshold < 10
} elif value < 0 {
    // script to be executed when value <= 10 and threshold >= 10 and value < 0
}
```

An if or elif statement can also be followed by an else statement. It allow to execute a part of the script only when all the previous conditions are false. It is introduced by the `else` keyword. The statement open a bloc of script that is executed if all the previous expressions gives `false`.

Example :
```mint
if value > 10 {
    // script to be executed when value > 10
} elif threshold < 10 {
    // script to be executed when value <= 10 and threshold < 10
} else {
    // script to be executed when value <= 10 and threshold >= 10
}
```

> **Note** : insert a new line between the expression and the `{` or between the `}` and the `elif` or `else` keyword is a syntax error. The block or next statement must follow immediately. This prevent some invalid states in the interactive mode.

## The switch statement

# Loop control structures

## The while statement

## The for statement

# Print control structures

## The print statement

## The parametrized print statement

# Exception handling control structures

## The try statement

## The catch statement
