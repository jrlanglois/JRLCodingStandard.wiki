## No Hungarian Notation

Do yourself a favour and forget about Hungarian notation. Pretend this relic from a derelict past never existed and stop using it.

Countless hours have been wasted during pull request reviews uselessly "fixing" variable names to suit a team's employed flavour of the notation.

Focus on the meaning and context behind names; allow the name to describe the purpose and **don't** _redundantly describe the properties_! Seriously, the type does this really well already!

Also, don't use `m_`! If your code is too confusing to differentiate between member variables, parameter names and function names, then you should rethink your names!