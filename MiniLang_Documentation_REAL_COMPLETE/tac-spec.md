
# MiniLang TAC Specification

Forms:
x := y  
x := y op z  
x := op y  

Control flow:
if x goto L1  
goto L2  
L1:  

Print:
print x

Operators:
+ - * /  
< <= > >= == !=  
&& || !

Temporaries:
t1, t2, t3...

Labels:
L1, L2, L3...

Example:
i := 0
L1:
t1 := i < 3
if t1 goto L2
goto L3
L2:
print i
t2 := i + 1
i := t2
goto L1
L3:
