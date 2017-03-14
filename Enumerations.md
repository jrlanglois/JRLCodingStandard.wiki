# Use Enumerations Over Macros and 32-bit Integral Constants

The following is much cleaner and less to type:
```c++
enum
{
    valueA = 0x0A,
    valueB = 0x0B,
    valueC = 0xFF,
    valueD = 0xF0,
};
```

Than this:

```c++
static const int valueA = 0x0A;
static const int valueB = 0x0B;
static const int valueC = 0xFF;
static const int valueD = 0xF0;
```

This sucks, because you forget about type safety:

```c++
#define valueA 0x0A
#define valueB 0x0B
#define valueC 0xFF
#define valueD 0xF0
```