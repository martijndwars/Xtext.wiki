Steps to take when transforming expression rules from Xtext to SDF  

* Original
* Conserve priorities & associativity  
  When transforming _Xtext_ to the intermediary language be careful of conserving the priorities & associativity
* Replace super-values  
  Replacing the subtype values (here _Addition_ & _Multiplication_) with _Expression_ 
* Convert intermediary Xtext to SDF  
  When all "beautification" have been made to the intermediary language, it can be transformed into SDF
* Remove any _x = x_ occurrence  
  In case of any occurrences of _Expression = Expression_, those rules should be removed in order to prevent infinite recursions