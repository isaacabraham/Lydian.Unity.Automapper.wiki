Policy Injection is a powerful mechanism in Unity to perform decoration and composition style patterns, encouraging separation of concerns and reusability. However, it can be somewhat difficult to implement. There are several steps to enable policy injection in Unity: -

1. Ensure that the Interception Extension has been loaded into Unity.
2. Create a call handler that implements the `ICallHandler` interface.
3. Create a policy that applies the call handler under certain circumstances (or use the `HandlerAttribute`).
4. Ensure that you register any types that you want to partake in Policy Injection with two `InjectionMembers`: -
    * `InjectionBehaviour<PolicyInjectionBehaviour>`
    * `Interceptor<InterfaceInterceptor>`

The Automapper simplifies this in two ways. Firstly, it automatically turns on the InterceptionExtension if required. Secondly, it replaces the need to do step 4 by simply marking the interface that you wish to participate in Policy Injection with the `[PolicyInjection]` attribute e.g.

    [PolicyInjection]
    interface IMyService { }
    class MyService : IMyService { }

    // Fluent alternative
    AutomapperConfig.Create()
                    .AndUsePolicyInjectionFor(typeof(IMyService));

    container.AutomapAssemblies("MyAssembly");

    // Interception Extension has now been enabled.
    // IMyService is now registered to MyService using the PolicyInjectionBehavior and InterfaceInterceptor.