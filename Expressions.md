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

#Example

A step by step example is given below:

Having the following XText grammar:

    Expression:
		Addition;

	Addition returns Expression:
		Multiplication ({Plus.left=current} '+' right=Multiplication)*;

	Multiplication returns Expression:
		PrimaryExpression ({Multi.left=current} '*' right=PrimaryExpression)*;

	PrimaryExpression returns Expression:		
		'(' Expression ')' | {Literal} Integer;

From this the following priority rules can be extracted:

	PrimaryExpression.Literal > Multiplication.Multi > Addition.Plus

And the following associativities can be extracted from the format of the rules:

	Multiplication.Multi 	{left}
	Addition.Plus			{left}

If we then replace the Sort names by their corresponding Super types, we get:

	Expression:
		Expression;

	Expression:
		Expression ({Plus.left=current} '+' right=Expression)*;

	Expression:
		Expression ({Multi.left=current} '*' right=Expression)*;

	Expression:		
		'(' Expression ')' | {Literal} Integer;

With the corresponding priority and associativity rules:
	
	Expression.Literal > Expression.Multi > Expression.Plus

	Expression.Multi	{left}
	Expression.Plus		{left}

This intermediate XText language, with the generated context-free priorities block can then be used to generate the final SDF3 file:

	context-free syntax
	
	//Expression = Expression (This rule gets removed, to prevent endless recursion)
	Expression.Plus = Expression ('+' Expression)*
	Expression.Multi = Expression ('*' Expression)*
	Expression = '(' Expression ')'
	Expression.Literal = Integer


	context-free priorities

	{Expression.Literal}>
		{left:Expression.Multi}>
			{left:Expression.Plus}

Then a final clean-up can change the rules into:

	context-free syntax
	
	Expression.Plus = Expression '+' Expression
	Expression.Multi = Expression '*' Expression
	Expression = '(' Expression ')'
	Expression.Literal = Integer


	context-free priorities

	{Expression.Literal}>
		{left:Expression.Multi}>
			{left:Expression.Plus}
		