# As of topics in 13.4 Conclusion
* tokens and lexing,
* abstract syntax trees,
* recursive descent parsing,
* prefix and infix expressions,
* runtime representation of objects,
* interpreting code using the Visitor pattern,
* lexical scope,
* environment chains for storing variables,
* control flow,
* functions with parameters,
* closures,
* static variable resolution and error detection,
* classes,
* constructors,
* fields,
* methods, and finally,
* inheritance.
## 1. abstract syntax trees
```
expression     → literal
               | unary
               | binary
               | grouping ;

literal        → NUMBER | STRING | "true" | "false" | "nil" ;
grouping       → "(" expression ")" ;
unary          → ( "-" | "!" ) expression ;
binary         → expression operator expression ;
operator       → "==" | "!=" | "<" | "<=" | ">" | ">="
               | "+"  | "-"  | "*" | "/" ;
```

Since the grammar is recursive—note how grouping, unary, 
and binary all refer back to expression—our data structure 
will form a tree. Since this structure represents the syntax 
of our language, it’s called a syntax tree.