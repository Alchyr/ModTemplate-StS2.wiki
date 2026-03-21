This template includes a file template for cards.

## Creating the File

First, create a folder to put your cards in. Most commonly this is simply called `Cards`. If you want additional organization you can make folders for rarity and/or type.

Right click the folder you created and choose `Add`. You should see the option for `Custom Card`.

<img width="649" height="284" alt="image" src="https://github.com/user-attachments/assets/b0514495-0512-4e48-af8a-df72f4f0dac5" />

If you enabled Publicization (only on empty mod template) when creating your project from the template, use the Publicized version.

Enter a name and create the file.

<img width="522" height="350" alt="image" src="https://github.com/user-attachments/assets/becd5869-01c2-4c2e-a8ba-00538130cdee" />

This should result in a class inheriting CustomCardModel with a few fields at the top highlighted. These are the "template" values.
The first one is cost. You can just type a number, which will replace `int`. After you're done setting a field, press TAB to move to the next one.

<img width="830" height="255" alt="image" src="https://github.com/user-attachments/assets/21e60147-5925-48c2-aa07-6574cca4d12b" />

The next 3 entries will open a dropdown. Use the up/down arrow keys and then press TAB after selecting the desired option, or just double-click on them.

You now have a card that has no effect. If using the character template, it should be inheriting an abstract named for your mod and will automatically be added to that character's card pool. Otherwise, you'll need to add it to a specific pool yourself.

## Card Pool

To add it to a card pool, add the `[Pool]` attribute above the class.

<img width="237" height="48" alt="image" src="https://github.com/user-attachments/assets/25b160e5-759a-488c-9b6f-df1969ce5abd" />

If making an Ironclad card, it would look like this.

<img width="427" height="52" alt="image" src="https://github.com/user-attachments/assets/fe0da62c-7953-4e75-b72b-127fcc3e8a85" />

The character and content mod templates will have an abstract class and file template already set up, but if you need to make your own, you can edit file templates at Ctrl+Alt+S (Settings) -> Editor -> File Templates -> C#.

<img width="954" height="735" alt="image" src="https://github.com/user-attachments/assets/13023046-13d1-46db-9758-19336864213a" />

Select the template you are using and replace `BaseLib.Abstracts.CustomCardModel` near the top with the full name of your abstract card class. Then, DO NOT click `Save` directly; click the dropdown arrow on the button and choose the `team-shared` option.

<img width="261" height="161" alt="image" src="https://github.com/user-attachments/assets/411103ac-3d8b-4267-81f9-c63b9d9628b3" />


## Localization

All localization will go in your `ModName` folder, which should contain `mod_image.png`.

<img width="182" height="52" alt="image" src="https://github.com/user-attachments/assets/07e2e397-83ba-42e9-b616-45571a0421f2" />

If it doesn't exist, create a `localization/eng` folder. (You can use a different language, but you will have to identify their folder names. It will be an [ISO 639-2](https://www.loc.gov/standards/iso639-2/php/code_list.php) code.) Inside that folder, create a `cards.json` file. This will hold the localization for all your cards.

<img width="195" height="220" alt="image" src="https://github.com/user-attachments/assets/c4d5b5cf-c091-45c9-9e28-2f514d1cb61e" />

Inside the `.json` file, simply add a pair of curly brackets if they are not present.

```
{

}
```

### Adding Localization for a Card

If you hover over your card's class name, you should see an error like this.

<img width="960" height="172" alt="image" src="https://github.com/user-attachments/assets/c59da329-ce14-45b3-ad91-0f10b05e1a56" />

This template uses a custom analyzer that will report missing localization, and can help with generating placeholder localization. Click the class name and press Alt+Enter. This should show a list of actions that can be taken.

<img width="464" height="94" alt="image" src="https://github.com/user-attachments/assets/83e9eca8-c2c6-4b95-ad91-06e486199077" />

Click the `Generate localization` option. This will generate some text above your class definition.

<img width="441" height="149" alt="image" src="https://github.com/user-attachments/assets/0badc0f6-f8a8-405c-8024-753298a4f634" />

Select it, cut it (ctrl+x), paste it into `cards.json`, and save the file.

<img width="379" height="66" alt="image" src="https://github.com/user-attachments/assets/65aace64-4eaa-415d-a549-43cf375c284a" />
<img width="353" height="72" alt="image" src="https://github.com/user-attachments/assets/27ccd045-0144-4963-b816-ba8688648c38" />

Your card should now have no errors.

## Functionality

TODO - 

A tutorial for a basic card will be added eventually, but regardless you are recommended to decompile basegame cards to see how they implement their effects.