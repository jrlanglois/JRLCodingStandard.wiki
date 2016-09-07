## Formatting Rules

If the conditionals span more than one line, wrap all associated bodies in curly braces.

```C++
//Do this:
if (foo == 3)
{
    doSomething();
    updateSomething();
}
else if (foo == 5)
{
    doSomethingElse();
}
else
{
    logSomething();
}

//...NOT this:
if (foo == 3)
{
    doSomething();
    updateSomething();
}
else if (foo == 5)
    doSomethingElse();
else
    logSomething();
```

## Assignment in Condition
The only time it is valid to assign in a variable in a condition is to store a temporary pointer.

_Always_ assign temporary pointers in the conditional to try and avoid possible nullptr dereferences.

```C++
if (ComplexClass* instance = getInstance())
   instance->doSomethingImportant();
else
    logMessage("Something failed.");
```

See [assignment rules](https://github.com/jrlanglois/TheJRLCodingStandard/wiki/Operators#storing-temporary-pointers-for-conditionals) for more details.

## Single Whitespace Line Rules

If a condition is computed before an `if` and is comprised of a single line of code, butt the code up against the conditional.
```C++
const bool test = somethingHappened() && somethingElseHappened();
if (test)
{
    //Do something important.
}
```

If a condition is computed before an `if` and is comprised of multiple lines of code, insert a space before the conditional.
```c++
const bool foo = somethingHappened() && somethingElseHappened();
const bool bar = otherStuffHappened() && weNeededMoreChecks();

if (foo && bar)
{
    //Do something important.
}
```