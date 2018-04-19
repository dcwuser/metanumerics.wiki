The easiest way to get Meta.Numerics is via the [NuGet](https://www.nuget.org/) package repository. Detailed instructions for doing so within both Visual Studio and Visual Studio Code are given below. We also give instructions for downloading Meta.Numerics directly without using a package repository.


### Visual Studio Code
[Visual Studio Code](https://code.visualstudio.com/) is a free code editor for Linux, Max, and Windows that supports the .NET languages and many others. To use any NuGet package within Visual Studio Code, first install the NuGet extension by clicking on the Extensions icon on the left icon panel, searching for "NuGet", and installing and re-loading the "NuGet Package Manager", which should appear. Once the NuGet package manager is installed and you have created a [.NET core project](https://docs.microsoft.com/en-us/dotnet/core/tutorials/with-visual-studio-code), select View > Command Palette and type ahead to select "NuGet Package Manager: Add Package". Type "Meta.Numerics" in the text box and select the version that you want to use when it is found. You should then be able to add Meta.Numerics namespace references and use our types and methods in the project code.


### Visual Studio
[Visual Studio](https://www.visualstudio.com/downloads/) is an integrated development environment for Windows that supports the .NET languages and many others. The Community Edition is available for free. To use Meta.Numerics in a Visual Studio project, right-click on the project in which you want to use it and select "Manage NuGet Packages" from the context menu. A NuGet window will open. Select the "Browse" tab of the window and enter "Meta.Numerics" in the search box. The Meta.Numerics package should appear in the search results. Click on it and then click the "Install" button in the information panel that appears. You should then be able to add Meta.Numerics namespace references and use our types and methods in the project code.

### Installer
You can get the Meta.Numerics assembly and documentation as a ZIP file or an MSI installer
from our Github [release page](https://github.com/dcwuser/metanumerics/releases).