### Overview
The Unity Automapper works to what I believe are the most common requirements _by default_. These are: -

* Registrations use the transient lifetime manager i.e. every call to Unity to resolve a type will create a new instance of that type.
* Only one implementation of an interface is expected. If more are found, an exception is thrown.
* All interfaces that are found and have suitable concrete implementations will be added to the container.
* Registrations do not take part in Policy Injection.

### Ways of applying customisations
There are times when you may want to do something different to the above on a case-by-case basis.  There are two different mechanisms in which to customisations to the Automapper can take place: -
   * [[Customisation through Attributes]]
   * [[Customisation through the Fluent API]]

### Complete list of customisations
The following customisations exist: -
   * [[LfetimeManagement]]
   * [[Ignoring Types]]
   * [[Multimaps]]
   * [[Named Mappings]]
   * [[Policy Injection]]