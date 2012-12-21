The Automapper currently can throw a single type of exception (the `DuplicateMappingException`) under two different circumstances: -

* [[You have multiple concrete types that implement the same interface]]
* [[You have multiple concrete types mapped with the same named registration]]