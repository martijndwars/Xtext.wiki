Steps to take when transforming expression rules from Xtext to SDF  

* Original  
  Following examples from _Arithmetic.xtext_ 
````
Expression:
	Addition;

Addition returns Expression:
	Multiplication (({Plus.left=current} '+' | {Minus.left=current} '-') right=Multiplication)*;

Multiplication returns Expression:
	PrimaryExpression (({Multi.left=current} '*' | {Div.left=current} '/') right=PrimaryExpression)*;

PrimaryExpression returns Expression:
	'(' Expression ')' |
	{NumberLiteral} value=NUMBER |
	{FunctionCall} func=[AbstractDefinition] ('(' args+=Expression (',' args+=Expression)* ')')?;
````
* Conserve priorities & associativity  
  When transforming _Xtext_ to the intermediary language be careful of conserving the priorities & associativity  
````
Addition : Multiplication('+' Multiplication)*  
Addition : Multiplication('-' Multiplication)*

Multiplication : PrimaryExpression('*' PrimaryExpression)*
Multiplication : PrimaryExpression('/' PrimaryExpression)*

PrimaryExpression : '(' Expression ')'
PrimaryExpression : Number
````
* Replace super-values  
  Replacing the subtype values (here _Addition_ & _Multiplication_) with _Expression_  
````
Expression : Expression('+' Expression)
Expression : Expression('-' Expression)

Expression : Expression('*' Expression)
Expression : Expression('/' Expression)

Expression : '(' Expression ')'
Expression : Number
````
* Convert intermediary Xtext to SDF  
  When all "beautification" have been made to the intermediary language, it can be transformed into SDF
````
Expression.Plus = Expression '+' Expression
Expression.Minus = Expression '-' Expression

Expression.Mult = Expression '*' Expression
Expression.Div = Expression '/' Expression

Expression : '(' Expression ')'
Expression : Number
````
* Remove any _x = x_ occurrence  
  In case of any occurrences of _Expression = Expression_, those rules should be removed in order to prevent infinite recursions