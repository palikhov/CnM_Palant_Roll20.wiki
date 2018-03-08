Provided macros
You will find that all the basic macros you will need are in the token macro bar which appears at the top of the map area when you click on your token (each are described below). You must have your token selected to use these buttons.
	• ⚔️ Init rolls initiative and sends it to the tracker. (the decimal on the end of the number represents your character's dexterity modifier, which is used to break ties.)
	• 💚 Adv gives you advantage on your next roll, but reverts to normal after that.
	• 💔 Dis gives you disadvantage on your next roll, but reverts to normal after that.
	• 💙 Persist allows you to give yourself "persistent" advantage or disadvantage on all your rolls until you click the button again and choose to roll "normally."
	• 🏹 Atks whispers a clickable list of your attacks to you in the chat. Click to make an attack.
	• 📙 Spells whispers a clickable list of your prepared spells to you in the chat, organized by level. Click to cast a spell.
	• ✔️ Checks whispers a clickable list of your ability and skill checks to you in the chat. Click one to make a check.
	• 🎲 Saves whispers a clickable list of your saving throws to you in the chat. Click one to make a save.
	• 💤 Rest allows you to take a long or short rest. This will automatically roll hit dice or replenish HP and half hit dice, depending on the length of the rest, as well as replenish any other resources which refill on a long or short rest, respectively.
	• 📄 Sheet whispers a miniature version of your character sheet to you in the chat log.
	• ⏩️ EOT allows you to end your turn, and advance the initiative order forward.
	• 🛠️ Utils gives you a clickable menu of several useful chat macros.
	• 🗺️ Nav allows you to switch between the maps I have made available to you.
	• ✨️ AOE allows you to browse and choose from AOE Special FX.
Token Action Bar vs Macro Bar (Intermediate)
The bar of buttons that appears at the top of the screen when you click your token is called the Token Action Bar. The bar at the bottom that appears when you create macro buttons for your character is called the Macro Bar. They both allow you to use macro buttons, but with slightly different functionality. You may not care, or you may prefer one or the other.

The bottom macro bar is nice because it allows you to rename, reorder, and color buttons, but it also doesn't ensure your token is selected when you run a macro since you don't have to click your token to access it. The Token Action Bar also allows me to create macros for you.

If you really want to move a token action bar macro to the macro bar and remove it from the token action bar, you can do that by clicking the token bar macro, then going to the chat and hitting the up arrow, then copying the text you got back into a new macro and checking the little "In Bar" box next to it, then telling me to remove your access to the token action macro. You absolutely should not move Init or EOT to the bottom macro bar, because having your token selected is very very important for those. 

If you want to move your token bar actions to the macro bar and not have to worry about keeping your token selected, you could replace all of the places in the code where it says "selected" with your character's name.

Resources for making your own macros (Advanced)
The Shaped Sheet
You will find that the names of many attributes are slightly different than in the OGL sheet. You can find the documentation for the shaped sheet here.
Custom Powercards
For those of you who want to make your own macros for things, I have included the powercards API for you to make use of in your macros if you want. You can also use the 5e-shaped template if you want, though it has a steeper learning curve and many more curly brackets to keep closed.
Creating More Characters
You can create as many new characters as you want to by clicking here, or by going to Character Creation > Attributes & Abilities, looking under the Abilities section, and clicking the little d20 button next to New-Character. 

Character abilities can be an efficient way of organizing macros, plus you might find it useful to create new characters if you're a druid, if you have a familiar or mount, if you summon often, etc.
API Scripts
I've included many API scripts to make everything as automated as it is. If you're interested, below is a list of scripts currently installed in this game. If you want me to install a particular script for your use, ask me about it. Itallicized scripts are currently disabled due to disuse but available if you ask me about them.
Some player uses available
	• TrackerJacker -- Graphical turnorder tracker, as well as status/condition marker tracking
	• 5e Shaped Companion -- Support script for the 5e Shaped Character Sheet - provides monster import, auto-ammo, auto-HD, auto-death saves, loads of config options and more
	• MapChange -- Provides an easy and user friendly way to move players between maps.
Player use
	• Custom Power Cards -- Allows macros to be formatted in a template-like manner using --tags (makes custom macros pretty, easily.)
	• CharSheet -- Allow players to create their own character sheets.
	• Ammo -- Provides inventory management for ammunition stored in an attribute of a character. (disabled currently, ask for re-enable)
	• emas -- Provides player !emas and !as commands.
	• Extended Expressions -- Extended roll expression syntax, supporting conditionals, variable references, bitwise operators, and more. (currently disabled, ask for re-enable.)
	• Customizable Roll Listener -- Customizable responses to API or non API chat messages.
Areas of Effect -- Allows players to place spell FX on the map.