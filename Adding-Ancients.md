

This guide is for adding new Ancients to the game. (WIP!)

# Creating the file

First up, create the class file of your new ancient. It can be within any folder of the project, you can organize your files how you like it.

<img width="569" height="211" alt="image" src="https://github.com/user-attachments/assets/b96a9370-0a3f-4d69-aac6-026c98f27c71" />


Then, make your new class extend BaseLib's CustomAncientModel. Doing this will show errors for missing information that we will add shortly.

<img width="485" height="84" alt="image" src="https://github.com/user-attachments/assets/9990c6ac-b9f3-4d1e-bb99-3b9937756328" />


To add your ancient to the list of available options, add the `[Pool(typeof(AncientEventModel))]` like so:

<img width="477" height="147" alt="image" src="https://github.com/user-attachments/assets/f8e07dde-f719-41c7-81a4-e50dfb89a3de" />



# Option Pools
(wip section)
This will determine what relics your ancient offers.

Override `MakeOptionPools` in your ancient class and provide an option pool like so:

<img width="676" height="207" alt="image" src="https://github.com/user-attachments/assets/d5d797a0-9fc1-4ac9-8b3e-fce8ea988b19" />

Three options from that pool will be selected randomly to be offered by your ancient.

You can also optionally make multiple pools by providing up to 3 arrays to the OptionPools constructor. If 2 pools are provided, 2 options will be selected from the first pool and one from the second. If 3 pools are provided, each option will be selected from a different pool.

# Localization

First, create the `ancients.json` file. It **must** be in the right folder : `[YourModName]/localization/eng`(changing `eng` to whatever language you're writing localization in). Create those folders if needed.

<img width="521" height="306" alt="image" src="https://github.com/user-attachments/assets/18f0ccba-77dd-4929-a964-5c8f7f04e2ec" />

We can now add localization for our ancient. Go back to your ancient class file, and `right click > Show context actions > Generate localization > any of the three options`

<img width="756" height="60" alt="image" src="https://github.com/user-attachments/assets/beebd179-8cb5-43c5-ba15-c58144d1fa8f" />

Copy (then delete from the class file) the generated text into `ancients.json`, between the brackets, and save the file. This should clear the error shown in the class file. If it doesn't, check the names and location of the folders.

The generated localization will add the minimal amount of text to your ancient: name, epithet, first dialogue (one line), and generic repeatable dialogue (one line). To add more, check on the [BaseLib wiki](https://alchyr.github.io/BaseLib-Wiki/docs/extras/ancient-dialogue.html).

# Assets

(section is wip)

## Images

Your ancient needs a run history icon (also used in dialogues), a map icon, and a map icon outline. There are methods in CustomAncientModel you can override in your ancient class to change the path on which the images will be expected.

## Scene

You will need to make a Godot scene to be used a background for your ancient.

# Pool Attribute

(wip)
With all that done, add `[Pool(typeof(AncientEventModel))]` just before the class declaration to add your ancient to the available options.



