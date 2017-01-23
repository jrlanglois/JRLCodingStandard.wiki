## Word Wrapping

Disable this feature in your editor.

### Reasoning

* Aim for predictable text positioning.
  * Formatting is inconsistent when using word wrapping.
  * Line breaking is distracting.
* You make it difficult for others to read your code if they do not use that feature.

Aim to have all of the precious text you spend your valuable time on looking the exact same, no matter where you bring it.

---

## Tabs vs Spaces

It's simple: **no tabs**. Instead, use 4 spaces.

### Reasoning 

To allow for my particular formatting and placement styles, and enforcing consistency across all text editors and IDEs.

---

## Newline/Line Ending

Configure all of your systems to use CRLF. This is to be absolutely sure your code will compile on Windows compilers. Most (if not all) *nix IDEs are compatible with it. Don't forget that [git has some settings to help cope with it](https://github.com/jrlanglois/TheJRLCodingStandard/wiki/General-Whitespace/_edit).

### Changing Line Endings in Popular IDEs

* [Xcode](http://help.apple.com/xcode/mac/8.0/#/dev8669bf801)
* [Visual Studio](http://stackoverflow.com/questions/3802406/configure-visual-studio-with-unix-end-of-lines)
* [Eclipse](http://stackoverflow.com/questions/5003830/automatic-eol-conversion-in-eclipse)
* [NetBeans](http://plugins.netbeans.org/plugin/46829/change-line-endings-on-save)

---

## Column Limitation

I am not a real fan of such a limit, but I do prefer keeping code within a half-window's space in an HD resolution view (as I typically have two code files open side-by-side).

If a group of lines are too long, it may indicate a higher-order breakdown; splitting the code into multiple lines, multiple functions, etc...

---

## Braces

[Allman style](https://en.wikipedia.org/wiki/Indent_style#Allman_style), where curly braces are on a separate line.

```c++
int foo()
{
    if (somethingHappened())
    {
        static int foo = 0;
        ++foo;
        return foo;
    }

    return 0;
}
```

This rule must apply the same to arrays when initialising them with a predetermined set of elements: braces must be on their own line.

```c++
static const char* daysOfTheWeek[] =
{
    "Sunday",
    "Monday",
    "Tuesday"
    //[...]
};
```

---

## Parentheses

Insert a single space before an opening parenthesis, unless the pair of parentheses are empty. Note that empty parentheses are not to have a space within them, nor after.

With that, always insert a space _after_ a comma when writing parameters, and **never** before.

```c++
void foo()
{
}

void foo (int a, int b)
{
}

//Perform foo:
foo();
foo (1, 2);
```

---

## Functions and Methods

When writing a function or method:
* Write the name on the same line as the return type.
* Insert only one single space after the return type.
* Insert only one single space after an explicit calling convention specifier.

```c++
void __stdcall foo()
{
}
```

If you want to distinguish a group of parameters, or if the line is too long, break multiple parameters up into a coherent set thereof.

Also, always line up the first parameter's type on the next line with the previous line's first type.

```c++
void foo (int firstX, int firstY,
          int secondX, int secondY)
{
    //Do stuff with these parameters
}

void bar (ComplexType& a,
          OtherType& b,
          Something& c)
{
    //Do stuff with these parameters
}
```

---

## Templates

To start, note that the function and method parameter rules apply the same to template parameters.

Never insert a space before or after a template declaration's chevrons.
```c++
template<typename Type>
void foo (Type a)
{
    //Achieve something grand with 'a'
}
```

Place templates on the line _before_ a function, method, `class` or `struct` declaration.

The function and method parameter rules apply the same to template parameters.

```c++
template<typename Type, typename OtherType>
void foo (Type a, OtherType otherA,
          Type b, OtherType otherB)
{
    //Do stuff with these parameters
}
```

Align templates on the line _before_ a function, method, `class` or `struct` declaration.
```c++
template<typename Type, typename OtherType>
void foo (Type a, OtherType otherA,
          Type b, OtherType otherB)
{
    //Do stuff with these parameters
}
```