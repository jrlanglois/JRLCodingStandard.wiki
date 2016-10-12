## Address-of and Dereference Operator Rules 

Consider the `*` and `&` operator as part of the type, and declare types as such:
```c++
const std::vector<int>& referenceToVector = otherVector;
```
```c++
const ComplexType* pointerToComplexType = &otherComplexType;
```
```c++
void foo (const Bar& bar);
```

## General Operator Rules

Put a single space before and after free-standing operators.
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

## Increment and Decrement Operators

Pre-increment and pre-decrement operators are always to be preceded by a space, but not followed by one.
```c++
int a = 0;
for (int i = 0; i < 100; ++i)
    a = i;
```

Post-increment and post-decrement operators are not to have a space preceding or following them.
```c++
int a = 0;
a--;
runSomething (a++);
```

### General Rules

Always use pre-increment and pre-decrement operators unless the conditions warrant a post-increment or post-decrement operator.

```c++
for (int i = 0; i < 100; ++i)
    doSomething();
```

## Not-Operator Rules

Always insert a space after the [NOT](http://en.cppreference.com/w/cpp/language/operator_logical) operator, but never before.
```c++
if (! someCondition)
{
    //Do something important.
}
```

## Custom Operators

When defining custom operators, the symbol must be attached to the keyword `operator`, followed by a space before the opening parenthesis.

Example:
```c++
//As a method of a class or struct:
bool operator== (const Type& other) const;
```