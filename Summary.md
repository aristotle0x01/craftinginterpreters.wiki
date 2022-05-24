# As of topics in 13.4 Conclusion
1. tokens and lexing
2. abstract syntax trees
3. recursive descent parsing
4. prefix and infix expressions
5. runtime representation of objects
6. interpreting code using the Visitor pattern
7. lexical scope
8. environment chains for storing variables
9. control flow
10. functions with parameters
11. closures
12. static variable resolution and error detection
13. classes
14. constructors
15. fields
16. methods, and finally
17. inheritance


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

## 11. closures
```
var a = "global";
{
  fun showA() {
    print a;
  }

  showA();
  var a = "block";
  showA();
}
```
using resolution to decide once and for all to avoid the subtle error in this case