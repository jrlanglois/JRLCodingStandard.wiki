### Address-of and Dereference Operator Rules 

Consider the `*` and `&` operator as part of the type, and declare types as such:
```
const std::vector<int>& referenceToVector = otherVector;
const ComplexType* pointerToComplexType = &otherComplexType;
void foo (const Bar& bar);
```

### Not Operator Rules

Always insert a space after the `!` operator.
```
if (! someCondition)
{
    //Do something important.
}
```