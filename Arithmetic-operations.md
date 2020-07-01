Operators are used to compute values from [[literals|Built-in types]] or [[variables|Variables]] and create expressions. Operators take one to three values and compute theme with a grouping order and a priority level. Some operators can also be overridden in a [[user defined type|User defined types]].

> **Note** : some parts of an expression can be written between the `(` and `)` operators to take the topmost priority level. Those expressions can also contains recursively other expressions between those operators witch take an higher level of priority.

# Operators precedence

Each operator have a priority level and a grouping order. It allow to write a full arithmetic expression and obtain the expected result without describing the order of application of each operation.

| Precedence | Operators | Associativity |
|------------|-----------|---------------|
| 1 (lowest) | `,` | Left-to-right |
| 2 | `\|\|`, `or` | Left-to-right |
| 3 | `&&`, `and` | Left-to-right |
| 4 | `\|` | Left-to-right |
| 5 | `^`, `xor` | Left-to-right |
| 6 | `&` | Left-to-right |
| 7 | `=`, `?:`, `:=`, `[]=`, `+=`, `-=`, `*=`, `/=`, `%=`, `<<=`, `>>=`, `&=`, `\|=`, `^=` | Right-to-left |
| 8 | `..`, `...` | Left-to-right |
| 9 | `==`, `!=`, `is`, `=~`, `!~` | Left-to-right |
| 10 | `<`, `>`, `<=`, `>=` | Left-to-right |
| 11 | `<<`, `>>` | Left-to-right |
| 12 | `+`, `-` | Left-to-right |
| 13 | `*`, `/`, `%` | Left-to-right |
| 14 | `!`, `not`, `~`, `typeof`, `membersof`, `defined` | Right-to-left |
| 15 | `++`, `--`, `**` | Left-to-right |
| 16 (highest) | `.`, `()`, `[]`, `{}` | Left-to-right |

# Move assignment

The move assignment operators assign a value to a [[variable|Variables]]. It is used to initialize a variable or to change its value. Those operators dose not work with types and can therefore not be overridden.

| Operator | Description | Override |
|----------|-------------|----------|
| `=` | Move the value of the right part to the variable on the left part | No |
| `+=` | Move by sum : alias for `a = a + b` | No |
| `-=` | Move by difference : alias for `a = a - b` | No |
| `*=` | Move by product : alias for `a = a * b` | No |
| `/=` | Move by quotient : alias for `a = a / b` | No |
| `%=` | Move by remainder : alias for `a = a % b` | No |
| `<<=` | Move by bitwise left shift : alias for `a = a << b` | No |
| `>>=` | Move by bitwise right shift : alias for `a = a >> b` | No |
| `&=` | Move by bitwise AND : alias for `a = a & b` | No |
| `\|=` | Move by bitwise OR : alias for `a = a \| b` | No |
| `^=` | Move by bitwise XOR : alias for `a = a ^ b` | No |

Those operators are not applicable to variables with constant reference.

# Copy assignment

The copy assignment operator [[cast|Type casting]] a value to the type of the value referenced by a [[variable|Variables]] and replace the current value of the variable. Once replaced, any variables referencing this value will give the new value.

This operator can be overridden by [[user defined types|User defined types]] to define how to [[cast|Type casting]] the expression and change its value. If the type dose not override this operator, it will only be applicable to values of the same type (because no [[cast|Type casting]] method is defined) and will clone the value of each member of the object recursively.

| Operator | Description | Override |
|----------|-------------|----------|
| `:=` | Copy the value of the right part to the value of the variable on the left part | Yes |

This operator is not applicable to the type [[package|Built-in types#package]] and to variables with constant value.

# Function call
