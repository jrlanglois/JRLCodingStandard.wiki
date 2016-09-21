## No Hungarian Notation

Do yourself a favour and forget about Hungarian notation. Pretend this relic from a derelict past never existed and stop using it.

Countless hours have been wasted during pull request reviews uselessly "fixing" variable names to suit a team's employed flavour of the notation.

Focus on the meaning and context behind names; allow the name to describe the purpose and **don't** _redundantly describe the properties (which the type does really well)_!

---

Take this [JUCE code](https://github.com/julianstorer/JUCE/blob/master/modules/juce_core/maths/juce_MathsFunctions.h#L358-L368) for example:
```c++
/** Converts an angle in degrees to radians. */
inline float degreesToRadians (float degrees) noexcept     { return degrees * (float_Pi / 180.0f); }
```

Lets Hungarian Notation-ise (?) it:
```c++
/** Converts an angle in degrees to radians. */
inline float degreesToRadians (float fDegrees) noexcept    { return fDegrees * (g_fPi / 180.0f); }
```

No only is it blatantly obvious that `degrees` is a `float` by looking just a bit to the left (though it is too much for some!), `float_Pi` is equally easy to understand!