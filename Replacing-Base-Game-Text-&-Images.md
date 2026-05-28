Before following any guide on this page, make sure you have created a template by following the steps in [Setup](https://github.com/Alchyr/ModTemplate-StS2/wiki/Setup) first. If you only want to replace assets, use the `Empty Slay the Spire 2 Mod` template.

## Replacing Card Images

- Open up your project folder in the godot editor
  - If using rider, you can click this button in the top right (If it doesn't appear, make sure your godot path in `Directory.Build.props` is correct)
<p>
  <img hspace="60" width="226" height="109" alt="The Start Godot Editor button in the top-right of Rider" src="https://github.com/user-attachments/assets/fd03a954-3aad-4a1b-8ea6-a09eeb798e64"/>
</p>

- Place your custom image(s) somewhere in your project folder (in `ModName/images` is a good place for them)
  - Image dimensions should be a multiple of 500x380 (e.g. 250x190 or 1000x760)

- Open your custom image in the File Editor pane of the godot editor and double click it to open it up in the inspector panel on the right. Find and copy the `Load Path` field
<p>
  <img hspace="30" width="472" height="456" alt="Godot editor inspector pane showing an image" src="https://github.com/user-attachments/assets/df14adab-594e-4b86-acba-3ee4d4d3cd6e" />
</p>

- Recreate the same folder structure as the base game card you want to replace the art of
  - Example: `images/atlases/card_atlas.sprites/ironclad/strike_ironclad.tres`
  - Look at [Extracting Assets and Text](https://github.com/Alchyr/ModTemplate-StS2/wiki/Extracting-Assets-and-Text) to see the base game folder structure for yourself

- In the godot editor, right click > `Create New` > `Resource` > select `CompressedTexture2D`
<p>
  <img hspace="30" width="641" height="280" alt="Godot editor showing the folder, then selecting Resource" src="https://github.com/user-attachments/assets/13da13c7-c28e-49bd-8f13-2b3dd2889284"/>
</p>

- Double click on the resource (`.tres` file) you created in a previous step, and paste the path you copied earlier into its `Load Path` field
<p>
  <img hspace="30" width="472" height="420" alt="Godot editor inspector pane showing an empty resource" src="https://github.com/user-attachments/assets/dc9793d4-38ce-4fae-aa0f-5dc9bbbed009" />
</p>


- Finally, [publish](https://github.com/Alchyr/ModTemplate-StS2/wiki/Setup#publishbuild) your project, and your changes should appear in-game

### Troubleshooting

The newest template version tries to minimize build/publish time by checking if there are any changes in the `ModName` folder and only creates the pck if there are. You don't want this because you need to place these files outside of that folder. To change this open your `.csproj` file (the file with the green icon that says `C#` in it), scroll to the bottom and in the line that says 
```xml
<Target Name="GodotPublish"...
```
 remove the following:
```xml
 and '$(IsInnerGodotExport)' != 'true'" Inputs="@(GodotResourceFiles)" Outputs="$(ModsPath)$(MSBuildProjectName)/$(MSBuildProjectName).pck
```


## Replacing Card Text

Since mods are loaded after the base game, using the same localization keys as the base game will cause your mod to replace base game localization.

For example, creating a file at `ModName/localization/eng/cards.json` with the following contents will change the title and description of ironclad's starter strike:

```json
{
    "STRIKE_IRONCLAD.title": "Strike 2",
    "STRIKE_IRONCLAD.description": "Electric Boogaloo"
}
```
Make sure to [publish](https://github.com/Alchyr/ModTemplate-StS2/wiki/Setup#publishbuild) so that your changes show up in-game.

The same pattern can be used to change any text in the base-game, look at [Extracting Assets and Text](https://github.com/Alchyr/ModTemplate-StS2/wiki/Extracting-Assets-and-Text) to get a reference of the existing localization.
