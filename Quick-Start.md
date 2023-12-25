### Introduction
The OrbisGL itself is just a library, therefore it requires an native entrypoint for the homebrew creation, this job is done by the "[PS4-OpenOrbis-Mono](https://github.com/marcussacana/PS4-OpenOrbis-Mono)" project, this project needs to be built using the OpenOrbis SDK, and considering that setup a C++ SDK isn't easy for anyone who never used the language, the OrbisGL includes an "Homebrew Template" that include all binaries prebuilt for your usage in debug or release builds.

### How to
For start it you will need a few things downloaded and installed in your machine, currently the template is ready for windows builds only.
1. **Install the Visual Studio 2022 SDK with .NET Core and .NET Framework 4 installed,**  
If you had trouble to install the .NET Framework and/or the visual studio keep asking to install it, [click here](https://stackoverflow.com/a/75651725/4860216)
2. **Install the [Jetbrains](https://www.jetbrains.com/rider/download/#section=windows) or [MonoDevelop](https://www.monodevelop.com/download/)**  
The VS2022 is just a shortcut to setup the environment, but you should use one of this two options since they are what support the mono remote debug feature.
3. **Download and Extract the Homebrew Template anywhere**  
The Homebrew template can be downloaded by [clicking here](https://github.com/marcussacana/OrbisGL/releases/download/v0.1/OrbisGL.Homebrew.Template.7z)
4. **Update the OrbisGL**  
This can be done by openning the cmd in the `main\OrbisGL` directory and running the command `git fetch`, you will need the git tool installed in your machine.
5. **Start Coding**
You can open the initial project `main\main.sln` in JetBrains or MonoDevelop.
6. **Build it!**
You will need open the "Developer Command Prompt for VS 2022" in the root directory of the homebrew template and run one of the following commands:  
- `Build-Windows debug`, Compiles a pkg build for debugging. When launching the application, it will freeze until the debugger is connected to port 2222.
- `Build-Windows release`, Compiles a pkg build for publication.
- `Build-Windows remote_debug`, Compiles a project build for remote debugging through [Itemzflow](https://github.com/LightningMods/Itemzflow). An NFSv3 server will be initiated, and you need to configure itemzflow to connect. Upon launching the application, it will also wait for a debugger connection on the same port 2222.
- `Build-Windows clear`, Clears compilation residues from the folder.

**PS: The commands are case-sensetive so take care!**