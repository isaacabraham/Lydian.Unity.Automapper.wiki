Out of the box, [[multimapping]](Multimaps) is a manual option i.e. you must turn it on on a case-by-case basis. You can change this by specifying the MultimappingByDefault mapping behaviour. This behaviour instructs the Automapper to use regular mappings unless multiple implementations for a given interface are found. If that is the case, it will act as though the Multimap option was applied for that interface.

           public interface ICommand { }
           class BackupCommand : ICommand { }
           class QuitCommand : ICommand { }

           container.AutomapAssemblies(new MappingOptions(MappingBehaviours.MultimapByDefault), "MyAssembly");

           // commands contains both BackupCommand and QuitCommand
           var commands = container.ResolveAll<ICommand>();