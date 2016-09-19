## Word Wrapping

Disable this feature in your editor.

### Reasoning

* You're throwing out consistent formatting when using word wrapping.
* You make it difficult for others to read your code if they do not use that feature.

Aim to have all of the precious text you spend your valuable time on looking the exact same, no matter where you bring it.

## Tabs vs Spaces

It's simple: **no tabs**. Instead, use 4 spaces.

### Reasoning 

To allow for my particular formatting and placement styles, and enforcing consistency across all text editors and IDEs.

## Newline/Line Ending

Configure all of your systems to use CRLF, only. This is to be absolutely sure your code will compile on Windows compilers.  All *nix IDEs are compatible with it, and [git has some settings to help cope with it](https://github.com/jrlanglois/TheJRLCodingStandard/wiki/General-Whitespace/_edit).

## Braces

[Allman style](https://en.wikipedia.org/wiki/Indent_style#Allman_style), where curly brackets are on a separate line.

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

## Column Limitation

I am not a real fan of such a limit, but I do prefer keeping code within a half-window's space in an HD resolution view (as I typically have two code files open side-by-side).

If a group of lines are too long, it may indicate a higher-order breakdown; by splitting the code into multiple lines,   multiple functions, etc...

## Parentheses

Insert a single space before an open parenthesis, unless the pair of parentheses are empty.
```c++
void foo()
{
}

void foo (int a, int b)
{
}
```