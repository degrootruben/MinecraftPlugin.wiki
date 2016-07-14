<h2><a name="commands">Commands</h2></a>
- [basickit](https://github.com/47b3n/MinecraftPlugin/wiki/BasicCoolPlugin-wiki!#basickit)
- [clrinv](https://github.com/47b3n/MinecraftPlugin/wiki/BasicCoolPlugin-wiki!#clrinv)
- [day](https://github.com/47b3n/MinecraftPlugin/wiki/BasicCoolPlugin-wiki!#day)
- [gm](https://github.com/47b3n/MinecraftPlugin/wiki/BasicCoolPlugin-wiki!#gm)
- [goto](https://github.com/47b3n/MinecraftPlugin/wiki/BasicCoolPlugin-wiki!#goto)

If a command is succesfully completed it shows a light purple message.
If it isn't succesfully completed it will show a red message.

<h3><a name="basickit">Basickit</a></h3>
The command /basickit gives you a stone-sword and a stone-pickaxe.
After that it shows you a message saying 'You've received the basic kit!'.

<h3><a name="clrinv">Clrinv</a></h3>
The command /clrinv cleares the inventory of the player who used the command.
After that it shows you a message saying 'Succesfully cleared your inventory!'.

<h3><a name="day">Day</a></h3>
The command /day sets the time today of the world where the player who used the command is in.
After that it shows you a message saying 'Changed the time to day!'.

<h3><a name="gm">Gm</a></h3>
The command /gm changes the gamemode of the player who used the command.
- /gm 0 sets the gamemode to survival.
- /gm 1 sets the gamemode to creative.
- /gm 2 sets the gamemode to adventure.
- /gm 3 sets the gamemode to spectator.

After that it shows you a message saying 'Changed gamemode to (gamemode)!'.

<h3><a name="goto">Goto</a></h3>
The command /goto opens a menu where you can click on an item 
which the teleports to the location which belongs to that item.
After that it shows you a message saying 'You have been teleported to (location)!'.


<h2><a name="events">Events</h2></a>
<h3> When players join the server </h3>
When a player joins the server a message in the chat is shown.
You can edit this file in ```plugins/BasicCoolPlugin/config.yml``` under ```WelcomeMessage```


