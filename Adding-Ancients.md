

This guide is for adding new Ancients to the game. (WIP!)

Adding an Ancient requires:
- a CustomAncientModel class for your ancient, provining asset file paths and the relic pool
- corresponding localization
- a scene for the background of the ancient event
- an icon for run history and dialogues
- a map icon with an outline

# Creating the file

First up, create the class file of your new ancient. It can be within any folder of the project, you can organize your files how you like it.

<img width="569" height="211" alt="image" src="https://github.com/user-attachments/assets/b96a9370-0a3f-4d69-aac6-026c98f27c71" />


Then, make your new class extend BaseLib's CustomAncientModel. Doing this will show errors for missing information that we will add shortly. It should look like this:

```C#
public class TestAncient : CustomAncientModel
{

}
```



# Option Pools
This will determine what relics your ancient offers.

Override `MakeOptionPools` in your ancient class and provide an option pool like so:

```C#
protected override OptionPools MakeOptionPools => new OptionPools(
    [
        AncientOption<Nunchaku>(),
        AncientOption<Lantern>(),
        AncientOption<ArtOfWar>()
        //more relic options
    ]
);
```

Three options from that pool will be selected randomly to be offered by your ancient.

You can also optionally make multiple pools by providing up to 3 arrays to the OptionPools constructor. If 2 pools are provided, 2 options will be selected from the first pool and one from the second. If 3 pools are provided, each option will be selected from a different pool.

# Localization

First, create the `ancients.json` file. It **must** be in the right folder : `[YourModName]/localization/eng`(changing `eng` to whatever language you're writing localization in). Create those folders if needed.

<img width="521" height="306" alt="image" src="https://github.com/user-attachments/assets/18f0ccba-77dd-4929-a964-5c8f7f04e2ec" />

We can now add localization for our ancient. Go back to your ancient class file, and `right click > Show context actions > Generate localization > any of the three options`

<img width="756" height="60" alt="image" src="https://github.com/user-attachments/assets/beebd179-8cb5-43c5-ba15-c58144d1fa8f" />

Cut the generated text and paste it into `ancients.json`, between the brackets, and save the file. This should clear the error shown in the class file. If it doesn't, check the names and location of the folders.

The generated localization will add the minimal amount of text to your ancient: name, epithet, first dialogue (one line), and generic repeatable dialogue (one line). To add more, check on the [BaseLib wiki](https://alchyr.github.io/BaseLib-Wiki/docs/extras/ancient-dialogue.html).

# Assets

## Images

### Map icon

The map icon is a 278x278 image. It has to be accompanied by a separate outline image of the same size (similarly to relics). The default name and location is `res://images/packed/map/ancients/ancient_node_[modID]-[ancientclassname].png` and `ancient_node_[modID]-[ancientclassname]_outline.png` (all lowercase).

You can also provide another path using the `CustomMapIconPath` and `CustomMapIconOutlinePath` properties in your ancient's class.

### Run history icon

This icon will be used in the run history as well as in dialogues.

It's a 88x88 image, and also has to have a separate outline image.

The default name and location is `res://images/ui/run_history/[modID]-[ancientclassname].png` and `[modID]-[ancientclassname]_outline.png` (all lowercase).

You can also provide another path using the `CustomRunHistoryIconPath` and `CustomRunHistoryIconOutlinePath` properties in your ancient's class.


## Scene

You will need to make a Godot scene to be used a background for your ancient.

