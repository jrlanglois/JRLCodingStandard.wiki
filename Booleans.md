## No Yoda Conditions

Most compilers are smart enough to catch improper or unexpected assignments in conditions. Static analysers should be even better at it.

That being said - write in a more English-like structure.

```
This is ugly:
if (0 == x)
    //[...]
```

```
Do this:
if (x == 0)
    //[...]
```

```
This will definitely throws warnings:
if (x = 0)
    //[...]
```