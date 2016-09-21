## Preface

Design your objects to be as [simple and straightforward](https://en.wikipedia.org/wiki/KISS_principle) as possible, and [achieve one single goal as best as possible](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)).

If your your non-computer-savvy friend can't make sense of your code, [give this article a read](http://stackoverflow.com/questions/550861/improving-code-readability).

And please, [document](https://github.com/jrlanglois/TheJRLCodingStandard/wiki/Documentation) all of your complex functions, and `class`' and `struct`'s public, protected (and maybe even private) methods! Jumping into a well documented library is helpful and appreciated, especially when the flow isn't obvious!

At the same time, even without documentation, your code should be relatively [self-documenting](https://en.wikipedia.org/wiki/Self-documenting_code).

---

## Declarations

Class/structure declarations are done on one line, with the body starting on the next line.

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

## Inherited Class Formatting

* Format your classes' and structures' inherited objects in one column.
* Sort the inherited objects from broadest to tightest scope.
* Sort the scope alphabetically.
* Always respecify the scope.
* Only use one space after the `class` and `struct` specifier.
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

## Copyability

Always disallow copyability, unless the design expects it.

If the design is not going to account for copyability or is going to disallow it, place the [`copy constructor`](http://en.cppreference.com/w/cpp/language/copy_constructor) and [`operator=`](http://en.cppreference.com/w/cpp/language/copy_assignment) (and [`move`](http://en.cppreference.com/w/cpp/utility/move) [editions](http://en.cppreference.com/w/cpp/language/move_constructor) where applicable) at the bottom most part of the `private` section of a `class` or `struct`. Be sure to not fill in these methods - not even for private uses (that would be a confusing design)! If you can, mark the functions with [`= delete`](http://en.cppreference.com/w/cpp/language/function#Deleted_functions).

If copyability is an expected behaviour, then manually fill in _all_ of the copying methods: [`copy constructor`](http://en.cppreference.com/w/cpp/language/copy_constructor) and [`operator=`](http://en.cppreference.com/w/cpp/language/copy_assignment) (and [`move`](http://en.cppreference.com/w/cpp/utility/move) [editions](http://en.cppreference.com/w/cpp/language/move_constructor) where applicable). Doing all of them guarantees consistent logic, avoiding default generated _assumed-to-be-fine-code-but-isn't_ from a potentially poor compiler. Sure, it's a bit more effort and risks mistakes on your end, but at least you can fix it!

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

class NotCopyable
{
public:
    NotCopyable() :
        bar (0)
    {
    }

private:
    int bar;

    //Note the placing of these functions in the private section of your class,
    //without bodies!
    NotCopyable (const NotCopyable& other);
    NotCopyable& operator= (const NotCopyable& other);
};
```

### 3rd Party Tips

Some 3rd party libraries have macros to help with this pattern:
* [JUCE](https://www.juce.com/): [`JUCE_DECLARE_NON_COPYABLE`](https://github.com/julianstorer/JUCE/blob/master/modules/juce_core/system/juce_PlatformDefs.h#L197-L223)
* [QT](https://www.qt.io/): [`Q_DISABLE_COPY`](https://doc.qt.io/qt-5/qobject.html#Q_DISABLE_COPY)

### Warning

Whatever you do, don't hurt your designs by creating a base-class to designate copyability or cloneability! Ask yourself what it means to be copyable, and design high-level classes to generate non-copyable objects for consumers of your code.

Good example:
* Use the [Factory Pattern](https://en.wikipedia.org/wiki/Factory_method_pattern)

Poor example:
* [`boost::noncopyable`](http://www.boost.org/doc/libs/master/libs/core/doc/html/core/noncopyable.html)