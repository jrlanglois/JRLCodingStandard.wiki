## Declarations

Class/structure declarations are done on one line, with the body starting on the next line.

```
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
* Sort the scope alphabetically
* Always respecify the scope.
* Only use one space after the `class` and `struct` specifier
* Only use one space before and after the colon (`:`) which is separating the class declaration and the base-list.

```c++
class Foo : public Bar,
            public SomethingUseful,
            protected OtherBar,
            private Rebar
{
};
```

## Copyability

Always disallow copyability, unless the design expects it. If it is an expected behaviour, then fill in all of the copying methods: copy constructor and `operator=`, and `move` editions if possible.

Some 3rd party libraries have macros to help with this pattern:
* [JUCE](https://www.juce.com/): [`JUCE_DECLARE_NON_COPYABLE`](https://github.com/julianstorer/JUCE/blob/master/modules/juce_core/system/juce_PlatformDefs.h#L197-L223)
* [QT](https://www.qt.io/): [`Q_DISABLE_COPY`](https://doc.qt.io/qt-5/qobject.html#Q_DISABLE_COPY)

```c++
class IAmCopyable
{
public:
    Foo();
    Foo (const Foo& other);
    Foo& operator= (const Foo& other);

    int bar;
};

Foo::Foo() :
    bar (0)
{
}

Foo::Foo (const Foo& other) :
    bar (other.bar)
{
}

Foo& Foo::operator= (const Foo& other)
{
    if (this != &other)
        bar = other.bar;

    return *this;
}

class NotCopyable
{
public:
    NotCopyable() :
        bar (0)
    {
    }

private:
    int bar;

    NotCopyable (const NotCopyable& other);
    NotCopyable& operator= (const NotCopyable& other);
};
```