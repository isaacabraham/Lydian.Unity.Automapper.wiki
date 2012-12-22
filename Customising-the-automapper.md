The Unity Automapper works to what I believe are the most common requirements by default. These are: -

* Registrations use the transcient lifetime manager i.e. every call to Unity to resolve an type will create a new instance of that type.
* Only one implementation of an interface is expected.
* All interfaces that are found and have suitable concrete implementations should be added to the container.

As there are times when you may want to do something different to the above, the following customisations exist. Note: All the examples use `[Attributes]`. If you prefer, you can also use the [fluent API](Customisation through the fluent api).

   * [[Singletons]]
   * [[Ignoring Types]]
   * [[Multimaps]]
   * [[Named Mappings]]
   * [[Policy Injection]]

There are two different mechanisms in which to customisations to the Automapper: -
   * [[Customisation through Attributes]]
   * [[Customisation through the Fluent API]]