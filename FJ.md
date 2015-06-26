# Converting Featherweight Java
```
grammar org.eclipse.xtext.example.FJ with org.eclipse.xtext.common.Terminals

generate fj "http://example.xtext.org/FJ"

Program :
	(classes += Class)*
	(main = Expression)? 
;

Type: BasicType | ClassType;

BasicType : basic=('int' | 'boolean' | 'String');

ClassType : classref=[Class];

TypedElement:
	Field | Parameter;

Class:
	'class' name=ID ('extends' extends=[Class])? '{'
		(fields += Field)*
		(methods += Method)*
	'}'
;

Field:
	type=Type name=ID ';'
;

Parameter:
	type=Type name=ID
;

Method:
	returntype=Type name=ID '(' (params+=Parameter (',' params+=Parameter)*)? ')' '{'
		body=MethodBody
	'}'
;
 
/*
	Method.Method = returntype:Type name:ID "(" params:{Parameter ","}* ")" "{" body:MethodBody "}"
*/ 

MethodBody:
	'return' expression=Expression ';'
;

Expression:
	TerminalExpression ({Selection.receiver=current} '.' message=Message )*
;
 
/* 
	Expression = TerminalExpression
	Expression.Selection = TerminalExpression TerminalExpressionMessage+ {left}
   	TerminalExpressionMessage = '.' message:Message
*/

Message:
    MethodCall | FieldSelection
;

MethodCall: name=[Method] '(' (args+=Argument (',' args+=Argument)*)? ')';

/* 
	MethodCall.MethodCall = name:MethodRef "(" args:{Argument ","}+ ")"
	MethodRef = ID
*/

FieldSelection: name=[Field]; 

/*
	FieldSelection.FieldSelection = name:FieldRef
	FieldRef = ID
*/

TerminalExpression returns Expression:
   This |
   Variable |
   New |
   Cast |
   Constant |
   Paren
;

This: variable='this';
Variable: paramref=[Parameter];

/*
	Variable.Variable = paramref:ParameterRef
	ParameterRef = ID
*/

New: 'new' type=ClassType '(' (args+=Argument (',' args+=Argument)*)? ')';

/*
	New.New = "new" type:ClassType "(" args:{Argument ","}* ")"
*/

Cast: '(' type=ClassType ')' object=TerminalExpression;
Paren returns Expression: '(' Expression ')'; 

Constant: IntConstant | BoolConstant | StringConstant;

StringConstant: 
	constant=STRING;

IntConstant:
	constant=INT;

BoolConstant:
	constant = ('true' | 'false');

Argument:
	Expression;
```

Other than the obvious name generation, the sections that have a comment included are the areas where we still need to improve upon. The comments show what the desired output would look like.