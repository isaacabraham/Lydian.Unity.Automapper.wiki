You may be interfaces or concretes in your assemblies that you do not want to ever be considered for automatic registration into Unity through the Automapper. In order to instruct the Automapper to ignore these, simply mark them with the `[DoNotMap]` attribute:

                 [DoNotMap]
                 public interface IMyService { }
                 [DoNotMap]
                 public class MyService { }

This customisation operates over both interfaces and concrete types.