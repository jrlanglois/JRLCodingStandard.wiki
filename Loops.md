# Purposeful Infinite Loops

Always use the `for (;;)` convention when creating infinite loops.

Example:
```c++
int update()
{
    for (;;)
    {
         if (shouldShutdown())
             break;

         //update variety of things

         if (somethingBroke())
             return 1;
    }

    return 0;
}
```