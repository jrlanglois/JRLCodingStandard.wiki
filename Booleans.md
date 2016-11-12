## No Yoda Conditions

Most compilers are smart enough to catch improper or unexpected assignments in conditions. Static analysers should be even better at it.

That being said - write in a more English-like structure.

```C++
//Do this:
if (x == 0)
    //[...]
```

```C++
//Don't do this. Read it out loud: "If zero is the same as 'x', do something."
if (0 == x)
    //[...]
```

```C++
//This will definitely throw warnings if you're using a modern compiler:
if (x = 0)
    //[...]
```