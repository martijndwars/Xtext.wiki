#### Complex Lists
````
p += Q(',' p += Q)* 
(p += Q(',' p += Q)*)?
````
Occurrences of potential complex lists in _Xtext_, can be transformed into the following equivalent
````
{p : Q ','}+
{p : Q ','}*
```` 

***

#### Alternatives 
````
(name=Import) => name: Import
(name+=Import)* => name: Import*
(name+=Import)+ => name: Import+
(name=Import)? => name: Import?
(name=Import Import) => name: Import Import 
````
Possible to use redundant alternatives inside _Xtext_, it is possible to lift the contents of these alternatives to remove the redundancies. 