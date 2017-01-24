When including a new file, use the best file for the context.

In C++, always use the C++ equivalent of the header. That is, unless you're in a tiny C context in a C++ codebase.

For example:
```c++
#include <cmath>

extern "C"
{
    //Obviously contrived as you should be using <cstdio>, but this is just an example.
    #include <stdio.h>
}
```