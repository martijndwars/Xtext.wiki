Xtext

```
Addition returns Expression:
  Multiplication ({Addition.left=current} '+' right=Addition)?;
```

Currently this gets turned into:

```
Addition = Multiplication
Addition.Addition = Multiplication '+' Addition
```

Semantically correct, but not beautiful.