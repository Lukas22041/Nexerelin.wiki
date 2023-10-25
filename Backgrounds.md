Backgrounds are an additional option that can be picked after the player chooses their faction. They do not appear for custom starts.
A background can be made to start the player with more cargo, with a unique skill, or to remember the choice for later and have it come up in dialogs, or pretty much anything else. The player can only pick one Background. A background gets its own intel entry after game creation.

![](https://imgur.com/GBkr2Pz.png)

## Implementing Backgrounds

To create a new background, you will have to first create a ``character_backgrounds.csv`` in your mods ``data/config/exerelin`` folder. To do this, go to the same folder location within the Nexerelin and copy its ``character_backgrounds.csv`` in to your own folder. When opening the CSV, it should look somewhat like this:

![](https://imgur.com/ry0nkos.png)

Clear out all the rows and fill them in with your own details.

**id**: Should be unique, recommended to use an acronym of your mods name as a prefix.  
**name**: The title that is shown for your background.  
**shortDescription**: The description shown right under the title, without being hovered over. Should be very short.  
**longDescription**: Shows on hover and in the intel.  
**order**: How the Backgrounds are ordered in the selection list, a lower number puts it higher in the list.  
**iconPath**: The path to the icon file that is supposed to be displayed.  
**plugin**: The classpath for the ``BaseCharacterBackground`` class that is supposed to be run, more details in the next section.

## The BaseCharacterBackground Plugin.

