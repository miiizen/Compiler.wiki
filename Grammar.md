## Language specification
This is a document detailing the specifics of the language implemented with this compiler.  My minimum viable product is a Turing complete language which can be used to implement basic to medium complexity programs.  We will start from the bottom up.

### Primitive types
The basic types included are numbers and string literals.  Numbers are represented as floats internally.  Numbers can be used in expressions, strings can be assigned to variables, passed into functions etc.  Strings outside of quotes must be keywords or identifiers.

```bnf
<digit> : [0-9]+
<number> ::= [<digit>]+.[<digit>]+

<id> : identifier ::= [a-zA-Z][a-zA-Z0-9]*
<string_lit> ::= " [\w*] "

<op> ::= ['+' | '-' | '*' | '/' | '^' | '%' | '=' | '>' | '<' | '!' | '|' | '&']+
<whitespace> ::= [' ' | '\n' | '\t']+
```

### Expressions and operators
The language covers most operators.

#### Assignment
```bnf
<assign_stmt> : <id> = <expr>
```
Variables are set with the `=` assignment operator.  They can be set to an expression, string literal or number.  They can be referenced with the identifier used to set them

#### Maths expressions
```bnf
<expr> = <math_expr> | <comp_expr> | <string_lit> | <number>

<prefix_op> = + | -
<infix_op> = + | - | * | / | ^
<math_expr> = <number> | [<prefix_op>] <math_expr> [<infix_op> <math_expr>] 
```

So, a math expression must be a digit with an optional prefix operator or infix operator and another math expression.  This should be clear from the `Parser::parseExpression()` method.

**Operators**

All following operators are valid as infix operators, only 2 are valid as prefixes.
- `+` 
   - **Prefix** : Makes operand positive
   - **Infix** : Addition
- `++`
    - **Postfix** : Add 1 to the operand
- `-`
    - **Prefix** : Makes operand negative
    - **Infix** : Subtraction
- `--`
    - **Postfix** : Subtract 1 from the operand
- `*`
    - **Infix** : Multiplication
- `/`
    - **Infix** : Division
- `^`
    - **Infix** : Left operand to the power of right operand.  This is right associative.

Ternary consitional operators are also implemented.
```bnf
<cond_expr> : <cond_expr> ? <expr> : <expr>
```

#### Comparison expressions
```bnf
<comp_op> : == | <= | >= | != | < | >
<comp_expr> : <expr> <comp_op> <expr>
```

A comparison expression should return `true` or `false`.  All of the operators above are infix.

**Operators**

- `==` : Equal to
- `<=` : Less than or equal to
- `>=` : Greater than or equal to
- `!=` : Not equal to
- `<` : Less than
- `>` : Greater than

### Conditional statements
```bnf
<block> : <assign_stmt>
        | <if_stmt>
        | <expr>

<if_stmt> : if <comp_expr> then <block> endif [else <block> endelse]
```

### Functions

Functions give names to reusable sections of code.

```bnf
<func_head> : def <id> ([<args>+]) <block> enddef
```

help i have no idea what i'm doing