Here are some tricks for implementing some standard functionality in OLP. I did the googling and scouring of StackOverflow for you. You're welcome.

This can be helpful if you get stuck, but half the fun is solving how to do what you want to in one line!

## Setting a variable
```py
globals().update(var = val)
``` 
is particularly useful, and simply equivalent to
```py
var = val
```

However, 
```py
locals().update(var = val)
``` 
does not work, since modifying locals() does not modify local variables.

Sometimes, the following is also applicable for defining local variables:

```py
[None for var in [val]]
``` 
(e.g. `[None for a in [1]]` sets `a=1` within the loop)

## Importing a module
One time use:
```py
__import__("module").function(*args)
```
or
```py
__import__("module").attribute
```

Multi-use:
```py
globals().update(module = __import__("module"))
```
Then use the module normally: `module.function(*args)` and `module.attribute`

From X import Y
```py
__import__("X", fromlist=("Y")).Y
```

## Control Flow
### If statements
Ternary operations in python don't allow elif or standalone if statements, so these can get long pretty fast.
```py
do_something() if a == b else False
```
is equivalent to 
```py
if a == b:
    do_something()
```

and
```py
foo() if a == b else bar() if a == c else foobar()
```
is equivalent to
```py
if a == b:
    foo()
elif a == c:
    bar()
else:
    foobar()
```

### Loops
#### For Loops
For loops are quite simple, and were the main reason I started doing OLP.
```py
[do_something() for _ in range(10)]
```
is equivalent to
```py
for _ in range(10):
    do_something()
```

For loops with if statements may not work exactly how you expect, since 
```py
[do_something() for _ in range(10) if a == b]
```
is equivalent to
```py
for _ in range(10):
    if a == b:
        do_something()
```
but
```py
[foo() if a == b else bar() for _ in range(10)]
```
is equivalent to
```py
for _ in range(10):
    if a == b:
        foo()
    else:
        bar()
```

#### While Loops
I spent a few weeks thinking about how to implement a while loop in one line, and my best implementation is currently in [olp.py](https://github.com/ShadowLugia650/olop/tree/master/src/olp/olp.py)
```py
__import__("olp", fromlist=("olp")).olp.primitives["while"](globals(), "a == b", "print(\"do_something()\")")
```
is equivalent to
```py
while a == b:
    do_something()
```

## Functions
Since standard python functions require multiple lines, we instead need to work with lambdas. 
```py
globals().update(foo = lambda a: globals().update(b = a * 3) or (b if b % 4 else 5))
# More about this "or" later...
```
would be equivalent to
```py
b = 0
def foo(a):
    global b
    b = a * 3
    if b % 4:
         return b
    else:
        return 5
```

A note on return values: Python evaluates `None or anything` = `anything`, so the first non-`None` and non-`False` value will be returned.

## Classes and Object Oriented Programming
I personally am not a big fan of OOP, but I have added some inheritance functionality to `olp.primitives`.

The best way I can think of for writing classes would be using dictionaries. (Lines separated for readability.)
```py
globals().update(MyClass = {"default_attr": "default_value"}) or \
globals().update(class_instance = {
    "superclass": MyClass, 
    "__init__": lambda self: __import__("olp", fromlist=("olp")).olp.primitives["inherit"](self) or \
        self.update({"subclass_attr": 0})
}) or \
class_instance["__init__"](class_instance) or \
print(class_instance["subclass_attr"], class_instance("default_attr"))
```
would be equivalent to
```py
class MyClass:
    def __init__(self):
        self.default_attr = "default_value"

class UnwrittenSubclass(MyClass):
    # This is the class that class_instance is an instance of
    def __init__(self):
        MyClass.__init__(self)
        self.subclass_attr = 0

class_instance = UnwrittenSubclass()
print(class_instance.subclass_attr, class_instance.default_attr)
```

### Modifying Existing Objects
You can add lambda methods to existing classes by doing the following. So far I have not found a OLP way to use this, but it may be helpful.
```py
# Class defined in a non-olp import someimport.py
class SomeClass:
    def afunc(self):
        dosomething()

SomeClass.anotherfunc = lambda self: dosomethingelse()
# I have tested the following, and none of them work:
SomeClass.__dict__.update(anotherfunc = lambda self: dosomethingelse())
# .__dict__ returns a mappingproxy, which doesn't have an update method. However, for some reason you can still assign to .__dict__ using indexing...
globals().update(SomeClass.anotherfunc = lambda self: dosomethingelse())
# globals cannot be used to update an attribute of something, since the attribute isn't a global variable. locals() can't be updated at all.
```

## Recursion
Since variables can only be used globally, recursion is particularly challenging. You may be able to use a global dictionary and track recursive call numbers, allowing you to access variables from within each recursive call (Again, lines added for readability):
```py
globals().update(r_dict = {}) or \
globals().update(r_func = lambda a, r: r_dict.update({str(r):a}) or (a + r_func(a-1, r+1) if a > 0 else 0))
```
so
`r_func(5, 0)` returns `15`, and updates `r_dict` to `{'0': 5, '1': 4, '2': 3, '3': 2, '4': 1, '5': 0}`

## Doing more than one thing

Due to the way Python—and most other programming languages—parse boolean statements, as long as each clause evaluates to `None` or `False`, the program will continue executing clauses separated by `or`. 

For Example:
```py
globals().update(a = 1) or print(a)
```
prints '1', since `globals().update()` always returns `None`, but
```py
[globals().update(a = i) for i in range(10)] or print(a)
```
will not print '9', since the first clause returns [None, None, ..., None], which python considers a valid "true" clause.

Note: you can get around this by using:
```py
[globals().update(a = i) for i in range(10)][0] or print(a)
```

You could also separate different clauses with `and` and ensure each clause evaluates to something other than `None` or `False`. 

e.g.
```py
[globals().update(a = i) for i in range(10)] and print(a)
```
will print '9'.

### Using functions with return values
If you're using a function with a return value where you are not actually using the return value you have two options:

You can set the return value to a variable:
```py
globals().update(tmp = funcwithret())
```

Or you could `and` it with False
```py
(funcwithret() and False)
```

## Using my OLP Primitives
1. Install OLP
```
pip install olop-ShadowLugia650
```
2. Import `olp`
```py
globals().update(primitives = __import__("olp", fromlist=("olp")).olp.primitives)
```
then
```py
primitives["while"](globals(), "a == b", "some_func()") 
```

## Limited Debugging
Python error messages, which are usually easy to follow, will become largely useless aside from telling you what kind of error you are encountering. Placing `print` statements at various points in the code can be helpful.

[PDB, the Python DeBugger](https://docs.python.org/3/library/pdb.html) can be used to some degree of effectiveness, by using
```py
import pdb
import myolpfile
pdb.run("myolpfile.mybuggyfunc()")
```
Then, using `s` to step through one "operation" at a time. However, it's still not *as* effective as normal python error messages.

## Building with Pyinstaller
If you attempt to build with Pyinstaller normally, it likely will not find the package imports, since Pyinstaller uses static analysis, and does not find calls to `__import__`. As such, you'll need to do 
```
pyinstaller YOUR_OLP_PROJECT --hidden-import IMPORT_1 --hidden-import IMPORT_2 ...
```
