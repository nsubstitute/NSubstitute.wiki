A full build of NSubstitute, including document/website generation and packaging, requires the following (in addition to .NET development tools):

* [Git](http://git-scm.com/). Git will need to be on your path to work with the project build script.
* *[Optional]* To build the documentation as well, you'll need [docfx](https://dotnet.github.io/docfx/). <br> 
You can install it as dotnet global tool 
```powershell
dotnet tool install -g docfx
```
An then run inside docs folder
```powershell
docfx build --serve --open-browser
```