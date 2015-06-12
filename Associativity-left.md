Xtext

```
Add returns Expression:
  Mul (({Plus.left=current} '+' | {Plus.left=current} '-') right=Mul)*;
```

(above is left-associative)

Currently translated into:

```
Addition.Addition = Multiplication Addition-SubRule-39* 
Addition-SubRule-39 = Addition-SubRule-39-SubRule-0 right:Multiplication 
Addition-SubRule-39-SubRule-0 =  "+" 
Addition-SubRule-39-SubRule-0 =  "-" 
```

But this is a list. What we are working on..

```
Add:
  Mul (({Plus.left=current} '+') right=Mul)*;

Add:
  Mul (({Minus.left=current} '-') right=Mul)*;
```

above has different semantics in Xtext, but our SDF will be correct again:

```
Add = Mul
Add.Plus = Add + Mul
Add.Minus = Add - Mul
```

and going further:

```
Exp = Mul
Exp.Plus = Exp + Exp {left}
Exp.Minus = Exp - Exp {left}
```

still looking whether this will cause problems down the line.