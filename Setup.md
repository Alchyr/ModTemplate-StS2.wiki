These steps will get you started with a project built on top of [BaseLib](https://github.com/Alchyr/BaseLib-StS2), a community-developed library that helps smooth the modding process.

1. Install a C# IDE. [Rider](https://www.jetbrains.com/rider/) or [Visual Studio](https://visualstudio.microsoft.com/) are common options. **Rider is recommended**, as Godot requires a .sln file and Visual Studio is moving away from those, making it more difficult to generate a project that uses one. This tutorial will primarily explain things in the context of Rider.

2. Download Dependencies
- Download latest [Megadot](https://megadot.megacrit.com/), or [Godot](https://godotengine.org/download/archive/) of the same version as the most recent Megadot release.
- Install [.NET SDK](https://dotnet.microsoft.com/en-us/download)
- Download [latest release of BaseLib](https://github.com/Alchyr/BaseLib-StS2/releases/) and put it in your Slay the Spire 2 mods folder. You can download the `.zip` or download the `.dll`, `.pck`, and `.json` individually.

3. In your IDE, open the terminal (`Alt+F12` in Rider) and run the command `dotnet new install Alchyr.Sts2.Templates` to install the template from NuGet (.NET's built-in package manager). If the option to open the terminal isn't there, create a new solution to get it to show up. You can also run this from any command line (as long as you've set up `dotnet` to be available).
* Alternatively, you can download this project from Github and add it as it as a template in Rider by starting from step 7 [here](https://www.jetbrains.com/help/rider/Install_custom_project_templates.html#create-custom-project-template). 

4. Go to File -> New Solution to create one with the included templates. 

<img width="902" height="693" alt="image" src="https://github.com/user-attachments/assets/13fc965c-18bc-4ffd-9d7f-ed34dbc3b35d" />
   
The project name should not contain any spaces. The format must be `.sln`. Enable `Put solution and project in same directory`. Expand "Advanced Settings" (in Rider) to adjust author and some other options. Also, it's usually a good idea to create a Git repository but it's up to you.

5. Update the filepaths at the top of the project (`.csproj`) file. Select the project

<img width="269" height="94" alt="image" src="https://github.com/user-attachments/assets/51afeac5-019a-4d62-9a4b-1c7da6a48823" />

and press F4 to open it in Rider.

There are sections in the project file for each operating system. The lines you will need to edit are the ones labeled `GodotPath` and `SteamLibraryPath`. After adjusting them, press the `Build` button (Hammer on the top bar, or through Build menu on bottom left).

<img width="231" height="104" alt="image" src="https://github.com/user-attachments/assets/55f4916e-7324-4152-b0fe-217d646b8404" />

This will give you an error if you have set the file paths up incorrectly. Adjust them as necessary. If using the character template and you get an error related to localization, you have set the file paths up correctly.

6. You can change the mod's display name in the mod's manifest `.json`. The file will have the same name as the project. Do not modify the id; this determines the names of the files the game will attempt to load. The other values can be modified for the mod you are making; see [the mod manifest documentation](https://github.com/Alchyr/ModTemplate-StS2/wiki/Modding-Basics#mod-manifest) for details.

7. If you are using the character template, you will need to generate the localization for the character. Open the character class in `YourModCode/Character/YourMod.cs`. It should have two errors like this; one for "character" localization and one for "ancient" localization.

<img width="1099" height="132" alt="image" src="https://github.com/user-attachments/assets/1766bd33-d989-478b-a13d-ee55d76423b8" />

For each one, push alt+enter and choose "Generate localization", then move the generated text to the appropriate file (`localization/eng/characters.json` and `localization/eng/ancients.json`).

<img width="488" height="83" alt="image" src="https://github.com/user-attachments/assets/af612cea-8e18-4006-9b45-46e126a382a3" />

Localization can be generated similarly for cards, relics, ancients, and other content. You can find the full list of supported types [here](https://github.com/Alchyr/StS2ModAnalyzers/blob/master/ModAnalyzers/ModAnalyzers/LocalizationAnalyzer.cs#L28).

If you are not using any BaseLib classes, you can simply remove the package reference from the `csproj` file.

You can find a WIP character mod using BaseLib [here](https://github.com/Alchyr/Oddmelt), which may be a useful reference.

## Publish/Build:
Right click the project and choose `Publish`. In Rider, choose `Local folder`. Publish options can be left as default. This project is set up for `Publish` to compile your code and the Godot `.pck` to the Slay the Spire 2 mods folder which is where they need to be for the game to detect them.

`Build` (faster) compiles your code and copies the `.dll` to your mods folder.

`Publish` (slower) does everything `Build` does, and also packages assets into a Godot `.pck` file.

> [!NOTE]
> If you modify any assets (localization, images, scenes, etc.), you must `Publish` for those changes to appear in-game.

Issues with publishing may occur if dotnet on system is not setup properly; can be worked around with `DOTNET_ROOT=~/.dotnet` (valid path to wherever dotnet is) at start of GodotPublish command.

## Running the game
After publishing, you should be able to run the game and see your mod in the mod list (under Settings -> Mod Settings).

If there is an active beta branch (with changes not in the default version of the game), you will generally need to be on that branch for BaseLib to work. You can switch branches in Steam by right-clicking Slay the Spire 2 and going to Properties -> Game Versions and Betas. See [the modding basics guide](https://github.com/Alchyr/ModTemplate-StS2/wiki/Modding-Basics#version-updates-and-the-beta-branch) for details.

## Next steps

After you've gotten things set up, you should read over [Modding Basics](https://github.com/Alchyr/ModTemplate-StS2/wiki/Modding-Basics) and [Decompiling](https://github.com/Alchyr/ModTemplate-StS2/wiki/Decompiling), which cover some of the things you'll need to know to start writing a mod.