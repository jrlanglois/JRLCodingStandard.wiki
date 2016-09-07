## Single Whitespace Line Rules

If a condition is computed before an `if` and is comprised of a single line of code, butt the code up against the conditional.
```
const bool test = somethingHappened() && somethingElseHappened();
if (test)
{
    //Do something important.
}
```

If a condition is computed before an `if` and is comprised of multiple lines of code, insert a space before the conditional.
```
const bool foo = somethingHappened() && somethingElseHappened();
const bool bar = otherStuffHappened() && weNeededMoreChecks();

if (foo && bar)
{
    //Do something important.
}
```

## Assignment in Condition
The only time it is valid to assign in a condition is to store a temporary pointer.

```
if (ComplexClass* instance = getInstance())
   instance->doSomethingImportant();
else
    logMessage("Something failed.");
```