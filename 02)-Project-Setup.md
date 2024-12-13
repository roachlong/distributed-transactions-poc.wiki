## Build the Project
After following the steps in the environment setup to download the project source code and open in VS Code or another code editor or IDE, we just need to make sure the required packages are installed.  If you open the project and get an error that states Nuget failed to restore packages then open up the terminal window ``` Ctrl+` ``` and follow the steps outlined below.

1) ```dotnet nuget list source``` should report ```No sources found.```
1) Then execute ```dotnet nuget add source "https://api.nuget.org/v3/index.json" --name "nuget.org"```
1) Now ```dotnet nuget list source``` will report the added source

Restart VS Code and the project should initialize and build successfully with ```dotnet build```.

## Install the Tools
Also, with the PoC we're using EF Core packages to initialize the database and you'll need to make sure you have the dotnet ef tools installed with your build.
```
dotnet tool install --global dotnet-ef --version 8.*
```