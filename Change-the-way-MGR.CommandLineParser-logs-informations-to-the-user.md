MGR.CommandLineParser logs informations about the parsing to the user via `MGR.CommandLineParser.IConsole` methods.
The default implementation (`MGR.CommandLineParser.DefaultConsole`) uses `System.Console` to write to the console.

To register your own implementation, see the [dependency resolver](The-dependency-resolver).