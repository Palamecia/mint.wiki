A script can be splited into several files. Each file with the `.mn` extension is a module. Modules can be reused from other modules by using the `load` keyword followed by the [[module path|Work with modules#Module path]].

Examlpe :
```mint
load system.file
load mint.lang
```

> **Note** : if a module is loaded in a [[control structure|Control-structures]], the module will be effectively loaded only if the script is executed.

# Module path
# Module context
# The main module