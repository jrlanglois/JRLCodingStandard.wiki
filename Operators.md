## Address-of and Dereference Operator Rules 

Consider the `*` and `&` operator as part of the type, and declare types as such:
```c++
const std::vector<int>& referenceToVector = otherVector;
const ComplexType* pointerToComplexType = &otherComplexType;
void foo (const Bar& bar);
```

## General Operator Rules

Put spaces before and after free-standing operators.
```c++
int a = 1, int b = 2;
const int c = a + b;
```
```c++
int a = 1;
a += 1;
a <<= 1;
```
```c++
int a = 0;
for (int i = 0; i < 100; ++i)
    a = i;
```

Pre-increment operators are always to be preceded by a space, but not followed by one.
```c++
int a = 0;
for (int i = 0; i < 100; ++i)
    a = i;
```

Post-increment operators are not to have a space preceding or following them.
```c++
int a = 0;
a++;
runSomething (a++);
```

## Not-Operator Rules

Always insert a space after the `!`-operator.
```c++
if (! someCondition)
{
    //Do something important.
}
```

## Storing Temporary Pointers for Conditionals

Always assign temporary pointers in the conditional to try and avoid possible nullptr dereferences.

See the [formatting rules](https://github.com/jrlanglois/TheJRLCodingStandard/wiki/Conditionals#assignment-in-condition) for more details.