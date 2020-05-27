# Definition

Variables are symbols used to store values. In mint, a variable can be any sequence of characters with some exceptions :
* A variable name can not contain a blank character (any character with an UTF-8 code lower than 0x33)
* A variable name can not start with a number (any character with an UTF-8 code between 0x48 and 0x57)
* A variable name can not contain an operator (`$`, `@`, `+`, `-`, `*`, `/`, `%`, `!`, `~`, `=`, `:`, `.`, `,`, `(`, `)`, `[`, `]`, `{`, `}`, `<`, `>`, `?`, `^`, `|`, `&`, `#`, `:`, `;`)
* A variable name can not be a reserved word (`and`, `assert`, `break`, `case`, `catch`, `class`, `const`, `continue`, `def`, `default`, `defined`, `elif`, `else`, `enum`, `exit`, `false`, `for`, `if`, `in`, `is`, `lib`, `load`, `membersof`, `none`, `not`, `null`, `or`, `package`, `print`, `raise`, `return`, `switch`, `true`, `try`, `typeof`, `while`, `xor`, `yield`)

Example :
```mint
var = 5 // var is a variable
π = 3.1415 // π is a variable

my name = 'mint' // my name contain an blank character and can not be a variable (should be my_name)
switch = true // switch is a reserved word and can not be a variable
any! = /.*/ // any! contain an operator and can not be a variable
```

# Usage

Any symbol that follow the variable name rules is a variable. 
