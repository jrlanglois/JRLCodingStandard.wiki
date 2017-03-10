## Formatting Rules

If a statement's body spans more than one line, wrap all associated statement bodies in curly braces.

```C++
//Do this:
if (foo == "okay")
{
    doSomething();
    updateSomething();
}
else if (bar == "neato")
{
    doSomethingElse();
}
else
{
    logSomething();
}
```

```C++
//...Not this:
if (foo == "okay")
{
    doSomething();
    updateSomething();
}
else if (bar == "neato")
    doSomethingElse();
else
    logSomething();
```

But, if all statement bodies are one liners, put them on separate lines and don't use braces.

```C++
if (foo == "okay")
    doSomething();
else if (bar == "neato")
    doSomethingElse();
else
    logSomething();
```

That is, unless you're denoting a consistent and simple pattern.

```C++
if (foo == "abc")          return 0;
else if (foo == "defgh")   return 1;
else if (foo == "hijklm")  return 2;

return -1;
```

## Assignment in Condition
The only time it is valid to assign a variable in a condition is to store a temporary pointer.

Always assign temporary pointers in the conditional to try and avoid possible `nullptr` dereferences.

```C++
if (ComplexClass* instance = getInstance())
    instance->doSomethingImportant();
else
    logMessage ("Something failed.");
```

### Caveat
The C++ standard allows the temporarily created pointer to be accessible in the `else if` and `else`, so be diligent!

## Single Whitespace Line Rules

If a condition is computed before an `if` and is comprised of a single line of code, butt the code up against the conditional.
```C++
const bool test = somethingHappened() && somethingElseHappened();
if (test)
{
    //Do something important.
}
```

If a condition is computed before an `if` and is comprised of multiple lines of code, insert a single line of space before the conditional.
```c++
const bool foo = somethingHappened() && somethingElseHappened();
const bool bar = otherStuffHappened() && weNeededMoreChecks();

if (foo && bar)
{
    //Do something important.
}
```

## Use Early Returns Where Possible

```c++
MyEnum ConvertStringToMyEnum (const std::string& source)
{
    if (source == "foo")
        return MyEnum::componentA;
    else if (source == "bar")
        return MyEnum::componentB;

    return MyEnum::defaultImportantValue;
}

std::string ConvertMyEnumToString (MyEnum value)
{
    switch (value)
    {
        case MyEnum::componentA: return "foo";
        case MyEnum::componentB: return "bar";
        case MyEnum::componentC: return "okay";

        default:
        break;
    };

    return std::string();
}
```