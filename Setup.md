1. Install C# IDE. Rider or Visual Studio are common options. Rider is recommended, as Godot requires a .sln file and Visual Studio is moving away from those, making it more difficult to generate a project that uses one. This tutorial will primarily explain in the context of Rider, and some features of the template may only work with Rider. You can find Rider [here](https://www.jetbrains.com/rider/).

2. Download Dependencies
- Download latest [Megadot](https://megadot.megacrit.com/) or [Godot](https://godotengine.org/download/archive/) of the same version.
- Install [.NET 9.0](https://dotnet.microsoft.com/en-us/download/dotnet/9.0)

3. Install template from NuGet with `dotnet new install Alchyr.Sts2.Templates`, or download project from Github. The Github project will likely be slightly more up-to-date. If you download the project, add it as a template in Rider by starting from step 7 [here](https://www.jetbrains.com/help/rider/Install_custom_project_templates.html#create-custom-project-template).

4. Create new solution using template. The format should be `.sln`. TEMPORARY: Your project name must come alphabetically after `BaseLib` for mod loading order. This should change in the future.
   
Make sure not to put any spaces in the project name, and enable `Put solution and project in same directory`. Expand "Advanced Settings" (in Rider) to adjust author and some other options.

5. Update the filepaths at the top of the `.csproj` file. Select the project

<img width="251" height="92" alt="image" src="https://github.com/user-attachments/assets/e9fbc231-da1d-46a7-8f36-b6c5b4bb1369" />

and press F4 to open it in Rider.

6. You can change the mod's display name in `mod_manifest.json`. Do not modify `pck_name` unless you also rename the project and adjust `project.godot`.

## Publish/Build:
Right click the project and choose "Publish". In Rider, choose `Local folder`. Publish options can be left as default. This project is set up for Publish to compile your code and the Godot .pck to the Slay the Spire 2 mods folder which is where they need to be for the game to detect them.

Usually you can just Build rather than Publish. This will only generate your code `.dll` and copy it over to the mods folder, but not the `.pck`, which is much faster. You will need to Publish when modifying any resource files.


Notes:

Issue with publishing may occur if dotnet on system is not setup properly; can be worked around with `DOTNET_ROOT=~/.dotnet` (valid path to wherever dotnet is) at start of GodotPublish command.

If you are not using any BaseLib classes, you can simply remove the package reference from the `csproj` file.


You can find a WIP character mod using BaseLib [here](https://github.com/Alchyr/Oddmelt)
