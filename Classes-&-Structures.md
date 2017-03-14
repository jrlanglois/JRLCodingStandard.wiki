## Preface

Design your objects to be as [simple and straightforward](https://en.wikipedia.org/wiki/KISS_principle) as possible, and [achieve one single goal as best as possible](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)).

If your junior software developer friend can't make sense of your high-level code, give these articles a read:
* http://stackoverflow.com/questions/550861/improving-code-readability
* https://blog.codinghorror.com/code-smells/
* http://mikamantyla.eu/BadCodeSmellsTaxonomy.html


Though your code should be relatively [self-documenting](https://en.wikipedia.org/wiki/Self-documenting_code), at least [document](https://github.com/jrlanglois/TheJRLCodingStandard/wiki/Documentation) all of your complex functions, and `class`' and `struct`'s `public`, `protected` (and maybe even `private`) methods. Jumping into a well documented library is helpful and appreciated, especially when the flow isn't obvious!

---

## Declarations

Class/structure declarations are done on one line, with the body starting on the next line.

Only use one space after the `class` and `struct` specifier.

```c++
struct ComposedObject
{
    int x, y;
};

template<typename Type>
class Thing : public Type
{
};
```

---

## Inherited Class Formatting

* Format your classes' and structures' inherited objects in one column.
* Sort the inherited objects from broadest to tightest scope.
* Sort the classes in the scope alphabetically.
* Always respecify the scope.
* Only use one space before and after the colon (`:`) which is separating the class declaration and the base-list.
* Always place the comma _after_ the `class`/`struct` name, _against_ the name.
  * This is to keep the code along the lines of regular English grammar.

```c++
class Foo : public Bar,
            public SomethingUseful,
            protected OtherBar,
            private Rebar
{
};
```

---

## Class/Struct Layout Rules

### Layout

* Unless there is only a need for the default scope which all variables and methods fall under, always specify the scope modifier.
 * But never respecify the same scope modifier.
* Order the scope modifiers by most open, down to the most closed.
* Only specify scope modifiers once - never respecify `class`/`struct` scope.
* If there are custom constructors, either:
 * Specify the default constructor.
 * Hide the default constructor in the `private` section of the `class`/`struct`.
* For every scope:
 * Always specify constructors first, in this order:
   * Default constructor first.
   * Custom constructors next.
   * Copy-constructor afterwards.
   * Move-constructor (if applicable).
   * Destructor.
 * Always specify custom operator after constructors.
 * Always specify custom methods

---

## Destructor

Only specify the destructor if:
* The class is intended to be derived from.
   * You must prefix it with `virtual` in this case.
* The class has a particular destruction sequence you need to adhere to.

---

## Copyability

Always disallow copyability, unless the design expects it.

If the design is not going to account for copyability or is going to disallow it, place the [`copy constructor`](http://en.cppreference.com/w/cpp/language/copy_constructor) and [`operator=`](http://en.cppreference.com/w/cpp/language/copy_assignment) (and [`move`](http://en.cppreference.com/w/cpp/utility/move) [editions](http://en.cppreference.com/w/cpp/language/move_constructor) where applicable) at the bottom most part of the `private` section of a `class` or `struct`. Be sure to not fill in these methods - not even for private uses (that would be a confusing design)! If you can, mark the functions with [`= delete`](http://en.cppreference.com/w/cpp/language/function#Deleted_functions).

If copyability is an expected behaviour, then manually fill in _all_ of the copying methods: [`copy constructor`](http://en.cppreference.com/w/cpp/language/copy_constructor) and [`operator=`](http://en.cppreference.com/w/cpp/language/copy_assignment) (and [`move`](http://en.cppreference.com/w/cpp/utility/move) [editions](http://en.cppreference.com/w/cpp/language/move_constructor) where applicable). Doing all of them guarantees consistent logic, avoiding default generated _assumed-to-be-fine-code-but-isn't_ from a potentially poor compiler. It's a bit more effort on your end, but at least you're ready to fix it - and static analysers are available to help prevent mistakes!

For more information, see the [Rule of three/Rule of five](https://en.wikipedia.org/wiki/Rule_of_three_(C%2B%2B_programming)).

```c++
class IAmCopyable
{
public:
    IAmCopyable() :
        bar (0)
    {
    }

    IAmCopyable (const IAmCopyable& other) :
        bar (other.bar)
    {
    }

    IAmCopyable& operator= (const IAmCopyable& other)
    {
        if (this != &other)
            bar = other.bar;

        return *this;
    }

    int bar;
};
```

```c++
class IAmNotCopyable
{
public:
    IAmNotCopyable() :
        bar (0)
    {
    }

private:
    int bar;

    IAmNotCopyable (const IAmNotCopyable& other);
    IAmNotCopyable& operator= (const IAmNotCopyable& other);
};
```

### 3rd Party Tips

Some 3rd party libraries have macros to help with this pattern:
* [JUCE](https://www.juce.com/): [`JUCE_DECLARE_NON_COPYABLE`](https://github.com/julianstorer/JUCE/blob/master/modules/juce_core/system/juce_PlatformDefs.h#L197-L223)
* [QT](https://www.qt.io/): [`Q_DISABLE_COPY`](https://doc.qt.io/qt-5/qobject.html#Q_DISABLE_COPY)

### Warning

Whatever you do, don't hurt your designs by creating a base-class to designate copyability or cloneability! Ask yourself what it means to make your object copyable, and design high-level classes to generate non-copyable objects.

Good:
* Use the [Factory Pattern](https://en.wikipedia.org/wiki/Factory_method_pattern)

Bad:
* [`boost::noncopyable`](http://www.boost.org/doc/libs/master/libs/core/doc/html/core/noncopyable.html)

---

## Don't Use the `this` Pointer

This is only for cases where you're passing the class instance down into other classes and functions.