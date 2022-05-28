## string interpolation
```
"${drink} will be ready in ${steep + cool} minutes."

=> ${drink} + " will be ready in " + ${steep + cool} + " minutes."
=> drink + " will be ready in " + steep + cool + " minutes."

first change ${xxx} into identifier, then treat it as expression, finally do string plus
```