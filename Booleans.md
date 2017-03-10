## No Yoda Conditions

One of many dated pet-peeves. Most compilers are smart enough to catch improper or unexpected assignments in conditions, and static analysers (which you better be running regularly!) should be even better at finding such problems!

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
//It is highly likely this throw warnings if you're using a modern compiler:
if (x = 0)
    //[...]
```

## Naming Conventions

Function names for `bool` are to start with a third-person indicative of the word `be`:
```C++
class Foo
{
public:
    bool isRunning() const;
    bool wasDoingSomethingImportant() const;
};
```

Boolean variables are to favour the same rules above, but in the event of a clashing name the variable must simply be a verb.

```C++
class Foo
{
public:
    Foo() :
        running (false),
        completedFirstAction (false),
        completedSecondAction (false)
    {
    }

    bool isRunning() const { return running; }

    bool hasCompletedAllActions() const { return hasCompletedFirstAction && hasCompletedSecondAction; }

private:
    bool running;
    bool hasCompletedFirstAction, hasCompletedSecondAction;
};
```

## General Comparisons

Don't compare directly to `true` or `false` as this is implicit knowledge.
```C++
if (foo())
    //Do stuff
```

Use the `!-operator` to check for `false` bools. Insert 1 space _after_ the exclamation point.
```C++
if (! bar())
    //Do stuff
```