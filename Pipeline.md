# Pipeline
This document describes the phases that an Xtext program goes through when converting it to Xtext.

## Phase 0: Pre-process Xtext
- Remove injections (i.e. ParserRule that results in only a keyword). Replace all references to the ParserRule by the keyword ad remove the ParserRule itself. This won't do any harm and it will make it possible to process dirty languages such as Alloy.

## Phase 1: Xtext to intermediate Xtext
- Expand rules
 - Expand optional rules into two rules: one without the optional and one with the optional as mandatory part
 - Expand each alternative into a separate rule without alternative
 - See whether unneeded alternatives arise, if so, remove these

## Phase 2: Add actions to rules
- Find rules without action
 - If anywhere in the rule there is an assignment, add an action using the feature name
 - Else don't add an action

## Phase 3: Extract Priorities from intermediate Xtext
- Extract Priorities
 - Find rules that return a rule
 - See whether any injected rule returns the same rule
 - Add appropriate priority
- Replace occurrences of rule by returned rule

## Phase 4: intermediate Xtext to SDF
- Turn 'ugly Xtext' into 'beautiful SDF'
 - Add associativity rules while doing so. Because in phase 1 the rules are expanded, the pattern for matching associativity is a bit different (e.g. for left associativity, instead of 'any' cardinality, we expect 'multiple' cardinality).

## Phase 5: Post-process SDF
- Extract associativity from SDF productions and then use those to add associativity in priority groups (using NaBL). See also #31.

# Example:

##Original Xtext:

     grammar org.eclipse.xtext.example.arithmetics.Arithmetics with org.eclipse.xtext.common.Terminals
		
		import "http://www.eclipse.org/emf/2002/Ecore" as ecore
		generate arithmetics "http://www.eclipse.org/Xtext/example/Arithmetics"
		
		Module:
			'module' name=ID
			(imports+=Import)*
			(statements+=Statement)*;
		
		Import:
			'import' importedNamespace=ImportName;
		
		ImportName:
			ID ('.' '*')?;
		
		Statement:
			Definition | Evaluation;
		
		Definition:
			'def' name=ID ('(' args+=DeclaredParameter (',' args+=DeclaredParameter)* ')')?
			':' expr=Expression ';';
		
		DeclaredParameter:
			name=ID;
		
		AbstractDefinition:
			Definition | DeclaredParameter;
		
		Evaluation:
			expression=Expression ';';
		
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
		
		terminal NUMBER:
			('0'..'9')* ('.' ('0'..'9')+)?;
		
		terminal INT returns ecore::EInt:
			'this one has been deactivated';
		
		terminal FOO : 'f' . 'o';

## After Phase 0
   Phase 0 can't clean up anything here, so the result is identical

## After Phase 1

    grammar org.eclipse.xtext.example.arithmetics.Arithmetics with org.eclipse.xtext.common.Terminals
	
	import "http://www.eclipse.org/emf/2002/Ecore" as ecore
	generate arithmetics "http://www.eclipse.org/Xtext/example/Arithmetics"
	
	Module:
		'module' name=ID
		(imports+=Import)*
		(statements+=Statement)*;
	
	Import:
		'import' importedNamespace=ImportName;
	
	ImportName:
		ID ('.' '*')?;
	
	==Begin Altered Section==

	Statement:
		Definition; 

	Statement:
	    Evaluation;
	
	__End Altered Section__

	Definition:
		'def' name=ID ('(' args+=DeclaredParameter (',' args+=DeclaredParameter)* ')')?
		':' expr=Expression ';';
	
	DeclaredParameter:
		name=ID;
	
	==Begin Altered Section==

	AbstractDefinition:
		Definition; 

	AbstractDefinition:
		DeclaredParameter;

	__End Altered Section__
	
	Evaluation:
		expression=Expression ';';
	
	Expression:
		Addition;
	
	==Begin Altered Section==

	Addition returns Expression:
		Multiplication (({Plus.left=current} '+') right=Multiplication)*;

	Addition returns Expression:
		Multiplication (({Minus.left=current} '-') right=Multiplication)*;
	
	Multiplication returns Expression:
		PrimaryExpression (({Multi.left=current} '*') right=PrimaryExpression)*;

	Multiplication returns Expression:
		PrimaryExpression (({Div.left=current} '/') right=PrimaryExpression)*;
	
	PrimaryExpression returns Expression:
		'(' Expression ')' 

	PrimaryExpression returns Expression:
		{NumberLiteral} value=NUMBER 

	PrimaryExpression returns Expression:
		{FunctionCall} func=[AbstractDefinition] ('(' args+=Expression (',' args+=Expression)* ')')?;
	
	__End Altered Section__

	terminal NUMBER:
		('0'..'9')* ('.' ('0'..'9')+)?;
	
	terminal INT returns ecore::EInt:
		'this one has been deactivated';
	
	terminal FOO : 'f' . 'o';

## After Phase 2:

	grammar org.eclipse.xtext.example.arithmetics.Arithmetics with org.eclipse.xtext.common.Terminals
	
	import "http://www.eclipse.org/emf/2002/Ecore" as ecore
	generate arithmetics "http://www.eclipse.org/Xtext/example/Arithmetics"
	
	Module:
		{Module} 'module' name=ID
		(imports+=Import)*
		(statements+=Statement)*;
	
	Import:
		{Import}'import' importedNamespace=ImportName;
	
	ImportName:
		ID ('.' '*')?;
	
	Statement:
		Definition; 

	Statement:
	    Evaluation;
	
	Definition:
		{Definition}'def' name=ID ('(' args+=DeclaredParameter (',' args+=DeclaredParameter)* ')')?
		':' expr=Expression ';';
	
	DeclaredParameter:
		{DeclaredParameter} name=ID;

	AbstractDefinition:
		Definition; 

	AbstractDefinition:
		DeclaredParameter;

	Evaluation:
		{Evaluation} expression=Expression ';';
	
	Expression:
		Addition;
	
	Addition returns Expression:
		{Plus} Multiplication (({Plus.left=current} '+') right=Multiplication)*;

	Addition returns Expression:
		{Minus} Multiplication (({Minus.left=current} '-') right=Multiplication)*;
	
	Multiplication returns Expression:
		{Multi} PrimaryExpression (({Multi.left=current} '*') right=PrimaryExpression)*;

	Multiplication returns Expression:
		{Div} PrimaryExpression (({Div.left=current} '/') right=PrimaryExpression)*;
	
	PrimaryExpression returns Expression:
		'(' Expression ')' 

	PrimaryExpression returns Expression:
		{NumberLiteral} value=NUMBER 

	PrimaryExpression returns Expression:
		{FunctionCall} func=[AbstractDefinition] ('(' args+=Expression (',' args+=Expression)* ')')?;
	
	terminal NUMBER:
		('0'..'9')* ('.' ('0'..'9')+)?;
	
	terminal INT returns ecore::EInt:
		'this one has been deactivated';
	
	terminal FOO : 'f' . 'o';

## After Phase 3:

    grammar org.eclipse.xtext.example.arithmetics.Arithmetics with org.eclipse.xtext.common.Terminals
	
	import "http://www.eclipse.org/emf/2002/Ecore" as ecore
	generate arithmetics "http://www.eclipse.org/Xtext/example/Arithmetics"
	
	Module:
		{Module} 'module' name=ID
		(imports+=Import)*
		(statements+=Statement)*;
	
	Import:
		{Import}'import' importedNamespace=ImportName;
	
	ImportName:
		ID ('.' '*')?;
	
	Statement:
		Definition; 

	Statement:
	    Evaluation;
	
	Definition:
		{Definition}'def' name=ID ('(' args+=DeclaredParameter (',' args+=DeclaredParameter)* ')')?
		':' expr=Expression ';';
	
	DeclaredParameter:
		{DeclaredParameter} name=ID;

	AbstractDefinition:
		Definition; 

	AbstractDefinition:
		DeclaredParameter;

	Evaluation:
		{Evaluation} expression=Expression ';';
	
	Expression:
		Expression;
	
	Expression:
		{Plus} Multiplication (({Plus.left=current} '+') right=Multiplication)*;

	Expression:
		{Minus} Multiplication (({Minus.left=current} '-') right=Multiplication)*;
	
	Expression:
		{Multi} PrimaryExpression (({Multi.left=current} '*') right=PrimaryExpression)*;

	Expression:
		{Div} PrimaryExpression (({Div.left=current} '/') right=PrimaryExpression)*;
	
	Expression:
		'(' Expression ')' 

	Expression:
		{NumberLiteral} value=NUMBER 

	Expression:
		{FunctionCall} func=[AbstractDefinition] ('(' args+=Expression (',' args+=Expression)* ')')?;
	
	terminal NUMBER:
		('0'..'9')* ('.' ('0'..'9')+)?;
	
	terminal INT returns ecore::EInt:
		'this one has been deactivated';
	
	terminal FOO : 'f' . 'o';

    =======================================================

	context-free-priorities

	{Expression.Multi Expression.Div} > {Expression.Plus Expression.Minus}
	{Expression.NumberLiteral Expression.FunctionCall} > {Expression.Multi Expression.Div}

## After Phase 4:

	module Arithmetic

	imports 
		Terminals

	context-free sytax

	Module.Module = "module" name:ID imports:Import* statements:Statement*

	Import.Import = "import" importedNamespace:ImportName

	ImportName = ID ImportNameKeywords?
	ImportNameKeywords = "." "*"

	Statement = Definition
	Statement = Evaluation

	Definition.Definition = "def" name:ID DeclaredParameterList? ":" expr:Expression ";"
	DeclaredParameterList.DeclaredParameterList = "(" args:{DeclaredParameter ","} ")"

	DeclaredParameter.DeclaredParameter = name:ID
	
	AbstractDefinition = Definition
	AbstractDefinition = DeclaredParameter

	Evaluation.Evaluation = expression:Expression ";"

	Expression.Plus = Expression "+" Expression 	{left}
	Expression.Minus = Expression "-" Expression 	{left}
	Expression.Multi = Expression "*" Expression	{left}
	Expression.Div = Expression "/" Expression		{left}
	Expression = "(" Expression ")"
	Expression.NumberLiteral = value:NUMBER
	Expression.FunctionCall = func:AbstractDefinitionRef ExpressionList?

	ExpressionList.ExpressionList = "(" args:{Expression ","} ")" 

	AbstractDefinitionRef = ID

	lexical syntax

	NUMBER = ([0-9]* ('.' [0-9]+)?) 
	INT = 'this one has been deactivated'
	FOO = 'f' SDF_WILDCARD 'o'

	context-free-priorities

	{Expression.Multi Expression.Div} > {Expression.Plus Expression.Minus}
	{Expression.NumberLiteral Expression.FunctionCall} > {Expression.Multi Expression.Div}