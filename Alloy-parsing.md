Alloy, parsing is a miracle. For example:

```
BinOp : 
	{BinOp}("||" | "or" | "&&" | "and" | "&" | "<=>" | "iff" |"+" | "-" | "++" | "<:" | ":>" | dot=Dot | "<<" | ">>" | ">>>");
```

first, the assignment of the dot is a bit strange. Second, because the operator is not assigned as a feature, it gets lost in the metamodel. The generated Java interface for BinOp looks as follows:

```
public interface BinOp extends EObject
{
	Dot getDot();

	void setDot(Dot value);
}
```

so who remembers what operator was used?