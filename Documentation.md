## System

Use [Doxygen](https://www.stack.nl/~dimitri/doxygen/manual/commands.html) for header documentation.

For implementation documentation, use the basic comment systems to explain a complex or non-obvious piece of code.

## Style

Use two asterisks to delineate the beginning of a class, function, method or variable comment.

### Rules 
* Only one space must follow the `/**`.
* The initial sentence must be a summary of the intent, or a well described intent in and of itself.
* This summary must be written in normal sentence case and end with a period.
* The summary must be written on the same line as the `/**`.
* If the comment is easy to read on one line, put it on one line!
* Otherwise, if the comment spans multiple lines, the closing `*/` must be on its _own_ line.
* Use simple newlines for separator lines.
  * Do not use a symbol to represent the beginning of a new line!
* Use the `@` symbol for commands.

```c++
/** Does stuff and things.

    This function is very important for... reasons.
*/
void foo();
```
```c++
/** A double-precision floating point representation of pi.

    @see https://en.wikipedia.org/wiki/Pi
*/
static const double pi = 3.141592654;
```
```c++
/** @see https://www.google.ca */
void foo();
```

## Command Rules

Do not redundantly specify default commands.

For example, do this to automatically make use of `@brief` and `@details`:
```c++
/** Does stuff and things

    Does an important bunch of stuff and things.
*/
void foo();
```

Do not specify the following commands, unless there's something legal telling you otherwise (use your best judgement!):
* `@author`
* `@version`
* `@date`
* `@pre`
* `@copyright`

Only use these commands in your code:
* `@internal`.
  * Only when `override`ing a method.
* `@code` and `@endcode`.
  * To show examples.
* `@param` to describe parameters.
  * `@param[in]` to describe _inputted_ parameters.
  * `@param[out]` to describe _outputted_ parameters.
* `@return` or `@returns` to describe the purpose behind the returned value or object.
* `@see`.
  * To point to other pieces code, like methods or variables.
  * To point to web URLs.
* `@bug`.
* `@warning`.