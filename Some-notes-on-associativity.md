Add:
	Mul ({Plus.left=current} '+' right=Mul)*;


If:
 - The 'Mul' are equal
 - There is _.left=current
 - Cardinality is * or +
Then
 - add left associative attribute



If:
 - There is _.left=current
 - Cardinality is none or ?
 - right=Addition and rule is named Addition as well
Then
 - add right associative attribute