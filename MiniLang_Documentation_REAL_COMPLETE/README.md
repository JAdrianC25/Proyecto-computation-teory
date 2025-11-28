
# MiniLang Compiler

MiniLang is a fully functional educational compiler implemented in Python.  
It demonstrates a full compilation pipeline including lexing, parsing, semantic analysis,
generation of Three-Address Code (TAC), and execution on a custom virtual machine (VM).

The compiler supports integer and boolean variables, expressions, conditionals, loops,
and printing.

---

##  Features
- Static type checking  
- Integers & booleans  
- Assignments  
- Arithmetic operators (+ - * /)  
- Relational operators (< <= > >= == !=)  
- Logical operators (&& || !)  
- if/else  
- while  
- print  
- TAC generation  
- Custom VM  
- 12-test suite  

---

## ▶ Usage

Compile:
```
python3 scripts/compile.py program.src out.tac
```

Run TAC:
```
python3 scripts/run.py out.tac
```

---

##  Documentation

- docs/language-spec.md  
- docs/architecture.md  
- docs/tac-spec.md  
- docs/tests.md  

---

## Release
Tag: v1.0
