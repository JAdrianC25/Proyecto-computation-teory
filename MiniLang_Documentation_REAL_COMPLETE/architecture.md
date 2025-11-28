
# MiniLang Compiler Architecture

# 1. Pipeline
source → lexer → parser → semantics → TAC → VM

# 2. Components
Lexer → tokens  
Parser → AST  
Semantic Analyzer → typed AST  
TAC Generator → IR instructions  
VM → executes TAC

# 3. Control Flow Translation

If/Else:

t1 := cond
if t1 goto Ltrue
goto Lfalse
Ltrue:
  ...
  goto Lend
Lfalse:
  ...
Lend:

While:

Lcond:
  t1 := cond
  if t1 goto Lbody
  goto Lend
Lbody:
  ...
  goto Lcond
Lend:

# 4. VM
- Dictionary for variables
- Temporary generation
- Label table
- Expression evaluator
