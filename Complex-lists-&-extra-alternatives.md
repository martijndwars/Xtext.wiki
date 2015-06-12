#### Complex Lists
````
p += P(',' p += P)* => {p : P ','}+
(p += Q(',' p += P)*)? => {p : P ','}*
````

***

#### Alternatives 
````
(name=Import) => name: Import
(name+=Import)* => name: Import*
(name+=Import)+ => name: Import+
(name=Import)? => name: Import?
````
Parenthesis from the _Xtext_ code are removed while the semantics are conserved.