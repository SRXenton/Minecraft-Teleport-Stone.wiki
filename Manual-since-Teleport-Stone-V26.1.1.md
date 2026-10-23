# General
This Datapack Version is made for Minecraft Java V26.3+. You can find other versions in the releases section

With this Minecraft data pack, you can create your own Teleport Network without needing any command expirence. Every player can use the stones to teleport. Only Admins have the option to Place/Edit/Delete the Stones. It is make for single- and multiplayer Worlds. All the commands (Init and Give Items) do you will need for this can found on this wiki and in the readme file.

Whenver a change is made to any of these Stones, the Teleport Stone Network is automatically updated, so no manual adjustments are requiered.

This datapack is also available on [Curseforge](https://www.curseforge.com/minecraft/data-packs/teleport-stone) and [Modrinth](https://modrinth.com/datapack/teleport-stone)


# Video - Presentation and Manual
[In English on YouTube](https://www.youtube.com/watch?v=ghsSRLfU-WM)


# How does it works (Details in the Run section)
Normal Player:
Right Click on the Teleport Stone open a dialog window with all Teleport Stone in the network. Press the Button from the Teleport stone, and you will teleport to this stone.

Admin:
Only Player with rights to run functions can use this option.
You can set the Teleport Stone with Item "Set Teleport Stone" on the desierd location.
The "Edit Teleport Stone" item allows you to change the name and delete the stone.
The last Item "Change Spawnpoint", allows you to change the spawn point of the Teleport Stones.


# Installation:

Install Path:
* Minecraft Local: .minecraft -> saves -> (World) -> datapacks
* Minecraft Server -> (World) -> datapacks

First Installation:
Github: Unpack the downloaded Zip file. Copy the folder Teleport_Stone_by_Xenton in the datapacks folder from your world
CurseForge/Modrinth: Put the downloaded Zip file in the datapacks folder from your world
Then start the world, or when you in your world, then type "/reload" and press enter

Update Datapack:
Close your world
Github:
- Remove in your world datapacks folder the folder Teleport_Stone_by_Xenton
- Unpack the downloaded Zip file. 
- Copy the folder Teleport_Stone_by_Xenton in the datapacks folder from your world
CurseForge/Modrinth:
- Remove in your world datapacks folder the old Version from this data pack. Filename like: Teleport-Stone_by_Xenton_V26.x.x.zip
- Put the new downloaded Zip file in the datapacks folder from your world

At least, start your world.


Check in Minecraft is datapack installed: /datapack list

This command show a list of all installed datapacks. 
CurseForge/Modrinth: The list must include in green brackets [file/Teleport-Stone_by_Xenton_V26.1.x (world)].
Github: The list must include in green brackets [file/Teleport_Stone_by_Xenton (world)]
If this not the case, check the installation path.
If the brackets are red, than you have to enable the datapack - Command exsample: /datapack enable "file/Teleport-Stone_by_Xenton_V26.1.1.zip" .
<img width="670" height="144" alt="image" src="https://github.com/user-attachments/assets/4e145fcb-2c90-4e1b-badb-23644f753d6e" />


This data pack make an auto initialization, by new install and update.


# Run:

Normal Player:
- Right Click on the Teleport Stone, click on the Button from the stone, do you will ported, and then you spawn at this Stone

Admin:
- On Multiplayer worlds: All Players with rights to run functions
- On Singleplayer: Do you need Creative Mode/Rights

Get Items: (Admin)
- To get the items run this command: /function x_ts__teleport_stone:give_items.
- The player who execute this function, will internal set to an Admin from this datapack

Use the Items:
- Item: Set Teleport Stone:
- - With this item in your hand, look at the position do you will wont to place a Teleport Stone, and with a right click, the Stone will be set. This will be clear a 3x3 block area at this point, after that the stone will be placed. The teleport network will then be updated. You will find the new Stone in the Teleportoverview.
-  Item: Edit Teleport Stone:
- - This item allows you to change the name and delete the stone. Right click with this item in your hand on the Stone opens an edit dialog window. There are two Buttons, "Edit Name" and "Delete".
- - Edit: Here you can enter the new name for the Teleport Stone
- - Delete: With this button, you delete this stone
- Item: Change Spawnpoint
- - With this item allows you to change the spawn point of the Teleport Stones. To do this, go near a teleport stone (Max 10 blocks away) at the new position for the spawn point, and right click with this item in your hand. This will set the new position on your current position.


# Picturs:
After Place: <br>
<img width="670" height="476" alt="image" src="https://github.com/user-attachments/assets/5692edba-4c72-4a54-921e-946148ef5723" /> <br>

Teleport Stones Overview (Picture is from BETA) <br>
<img width="374" height="233" alt="image" src="https://github.com/user-attachments/assets/782354a0-3d53-433a-af3d-6532207d693a" /> <br>

The 3 Adminitems: <br>
<img width="149" height="72" alt="image" src="https://github.com/user-attachments/assets/7239ef78-32f9-4f99-8b87-91035d08e56a" /> <br>
<img width="607" height="127" alt="image" src="https://github.com/user-attachments/assets/93e3c088-d6dd-48fd-b98c-0dbb54231d65" /> <br>
 <br>


