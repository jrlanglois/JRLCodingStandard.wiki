## Encoding

For all compilers, old and new, comments and code must be written in [ASCII](https://en.wikipedia.org/wiki/ASCII). There is no guarantee that a compiler will work fine with just any code page - some even throw warnings! (e.g.: [Microsoft Visual Studio C4819](https://msdn.microsoft.com/en-us/library/ms173715.aspx))

### Reasoning 

You definitely don't want to pick up source code and have to port it to an old compiler, only to waste time fixing encoding (how boring!). Your time is better spent developing features and fixing bugs!

---

## Spelling

Comments and code must be written using [Canadian English](https://en.wikipedia.org/wiki/Canadian_English), favouring the British side of spelling.

### Suffixes

* Use `-our` as in _colour_, instead of _color_.
* Use `-ise` as in _vectorise_, instead of _vectorize_.
  * Applies to all variations of `-ise`, such as `-ising`, `-isable`, `-ises` and `-isation`.
* Use `-tre` as in _centre_, instead of _center_.

### Other Miscellaneous Word Examples

* Use _travelling_ instead of _traveling_.
* Use _grey_ instead of _gray_.

---

## General Wording Rules

Nothing I hate more than reading code that has the tone of a crappy 80s computer, where the coder tried to jam as much functionality without naming anything worth a damn. This is still a prevalent way of thinking still today; by mathematicians who fancy software development, but especially by people who lack the ability to empathise with readers.

Write code that is understandable, legible, and without abbreviations - not just by you, but by others too.

Go the whole way to make names descriptive and effortless to digest, and definitely use comments if you think it will help!

---

## General Formatting

Variables, functions and enumerator definitions are to be `camelCase`. All other identifiers are to be formatted in `PascalCase`.
```c++
enum MyEnumeration
{
    valueA,
    valueB
};

class Foo
{
public:
    virtual int getBar() const
    {
        static const int bar = 4;
        return bar;
    }
};
```

### Macros

Macros are unique in that they should be all-caps.

```c++
#define USE_AN_IMPORTANT_FEATURE 1
```