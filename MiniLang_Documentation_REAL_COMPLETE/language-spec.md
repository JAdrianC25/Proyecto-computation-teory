
# MiniLang Language Specification (v1.0)

MiniLang is a small educational imperative language.

# 1. Lexical Structure
Keywords: int, bool, if, else, while, print, true, false

Operators:
Arithmetic: + - * /
Relational: < <= > >= == !=
Logical: && || !
Assignment: =

Identifiers: [a-zA-Z_][a-zA-Z0-9_]*
Literals: integers, true, false

# 2. Types
int  
bool  
No implicit conversions.

# 3. Grammar (EBNF)

program     ::= decl* stmt*

decl        ::= type IDENT ";"

type        ::= "int" | "bool"

stmt        ::= assign ";"
              | "print" "(" expr ")" ";"
              | "if" "(" expr ")" block ("else" block)?
              | "while" "(" expr ")" block

assign      ::= IDENT "=" expr

block       ::= "{" stmt* "}"

expr        ::= logic_or

logic_or       ::= logic_and ("||" logic_and)*
logic_and      ::= equality ("&&" equality)*
equality       ::= relational (("==" | "!=") relational)*
relational     ::= additive (("<" | "<=" | ">" | ">=") additive)*
additive       ::= multiplicative (("+" | "-") multiplicative)*
multiplicative ::= unary (("*" | "/") unary)*
unary          ::= ("-" | "!") unary | primary
primary        ::= NUMBER | "true" | "false" | IDENT | "(" expr ")"

# 4. Semantics
- Variables must be declared.
- No redeclarations.
- Assignment requires exact type match.
- Arithmetic requires int.
- Logical requires bool.
- Relational inputs int → outputs bool.

# 5. Runtime
true = 1  
false = 0  
print(expr) outputs integer/boolean.

# 6. Errors
- Undeclared variable  
- Type mismatch  
- Wrong operator  
- Missing semicolon  
