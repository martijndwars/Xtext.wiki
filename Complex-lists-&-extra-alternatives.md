#### Complex Lists

````
p += P(',' p += P)* => {p : P ','}+
(p += P(',' p += P)*)? => {p : P ','}*
````

***

#### Alternatives 
The following Xtext syntax is valid but tends to clutter the AST. When transforming it to SDF the alternatives are removed but the semantics is preserved.
````
(Xtext) => SDF
(Import) => Import
(Import)* => Import*
(Import)+ => Import+
(Import)? => Import?
````