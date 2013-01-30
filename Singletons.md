If you wish, you can mark an interface as a Singleton. This will instruct the Automapper to register the mapping using Unity's `ContainerControlledLifetimeManager`, which in effect acts as a Singleton.

    // Attributes
    [Singleton]
    public interface IMyService { }
    public class MyService : IMyService { }

    // Fluent
    AutomapperConfig.Create()
                    .AndMapAsSingleton(typeof(IMyService));
           
    var a = container.Resolve<IMyService>();
    var b = container.Resolve<IMyService>();
           
    // a and b are the same object.

Note that this customisation operates only over interfaces.