### Setting a variable:
`globals().update(var = val)` or `locals().update(var = val)`
Sometimes, the following is also applicable
`[var for var in [val]]` (e.g. `[a for a in [1]]` sets a=1 within the loop)

### Importing a module:
One time use:
`__import__("module").function(*args)` or `__import__("module").attribute`
Multi-use:
`globals().update(module = __import__("module"))`, then use the module normally: `module.function(*args)` and `module.attribute`

### While loop:
I spent a few weeks thinking about how to implement a while loop in one line, and my best implementation is currently in 
`__import__("olp").primitives["while"]`

### Doing more than one thing:

Due to the way Python—and most other programming languages—parse boolean statements, as long as each clause evaluates to `None` or `False`, the program will continue executing clauses. 

You could also separate different clauses with `and` and ensure each clause evaluates to something other than `None` or `False`.
For Example:
```
globals().update(a = 1) or print(a)
```
prints '1', since `globals().update()` always returns `None`, but
```
[globals().update(a = i) for i in range(10)] or print(a)
```
will not print '9', since the first clause returns [None, None, ..., None], which python considers a valid "true" clause.

Note: you can get around this by using:
```
[globals().update(a = i) for i in range(10)][0] or print(a)
```