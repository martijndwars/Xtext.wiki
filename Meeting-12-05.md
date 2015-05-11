Questions:
 - Best way to include SDF pretty printer in Xtext project? Currently, just copied the src-gen into sdf/src-gen and changed all relative paths.
 - Single quotes vs. double quotes?
 - Reason for error on constructor `Keyword` (but build succeeds)?
 - How to pretty print parenthesis? E.g. parsing "ID = ([a-z] | [0-9]) [a-z]" looses the parenthesis, so when pretty printing you actually get something else. Is there a constructor that will add parenthesis when pretty printing? Edit: currently using [Parenthetical](https://strategoxt.org/Spoofax/TemplateLanguage#Parenthezation), but wouldn't it be possible to do this automatically?