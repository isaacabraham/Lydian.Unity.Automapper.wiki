If you wish, you can mark an interface as a Singleton. This will instruct the Automapper to register the mapping using the ContainerControllerLifetimeManager, which in effect acts as a Singleton.

           [Singleton]
           public interface IMyService { }
           public class MyService : IMyService { }
           
           var a = container.Resolve<IMyService>();
           var b = container.Resolve<IMyService>();
           
           // a and b are the same object.

Note that interfaces, not concretes should be marked as singletons.