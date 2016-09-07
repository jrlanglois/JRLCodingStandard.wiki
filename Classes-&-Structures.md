### Inherited Class Formatting

* Format your classes' and structures' inherited objects in one column.
* Sort the inherited objects from broadest to tightest scope.
* Sort the scope alphabetically
* Always respecify the scope.
* Only use one space after the `class` and `struct` specifier
* Only use one space before and after the base-list's `:`

```
class Foo : public Bar,
            public SomethingUseful,
            protected OtherBar,
            private Rebar
{
};
```