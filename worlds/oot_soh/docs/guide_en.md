# Ship of Harkinian Setup Guide

# Required Software

- Archipelago Client v0.6.7 or higher for creating yaml files and generating games which can be found [here](https://github.com/ArchipelagoMW/Archipelago/releases/latest)
- The .apworld found on our [releases](https://github.com/HarbourMasters/Archipelago-SoH/releases/latest) page for creating yaml files and generating games
- A separate version of Ship of Harkinian (see releases [here](https://github.com/HarbourMasters/Archipelago-SoH/releases/latest)). Windows, Linux (including Steam Deck) and Mac are supported! The main Ship of Harkinian build cannot be used for AP at this time.
- An Ocarina of Time ROM. Every version of OoT that isn't Master Quest is supported, with MQ support coming down the line at some point.

# Installation

## Installing the APWorld and obtaining Settings File

In the Archipelago launcher, choose "Install APWorld" and pick the `oot_soh.apworld` file that can be found on the [releases](https://github.com/HarbourMasters/Archipelago-SoH/releases/latest) page, alternatively you can also double click the APWorld to install it.  
Afterwards, in the Archipelago launcher, you can use the built-in `Options Creator` which you can find inside the Archipelago Launcher itself, alternatively you can use `Generate Template Options` to create a YAML for manual editing which will be named `Ship of Harkinian.yaml`, there is also presets that can be found in the presets folder after generating template options.

## Installing Ship of Harkinian

Unzip your zip file that can be found on the [releases](https://github.com/HarbourMasters/Archipelago-SoH/releases/latest) page to a folder of your choosing.  
Launch the game, upon opening you will be asked to generate a o2r file, this is where you provide your ROM, The SoH discord also has a guide to help you extracting your ROM from whichever physical copy you own.  
Once you reach the title screen you have installed Ship of Harkinian.

If you want to know more about Ship of Harkinian itself, please check out the [Ship of Harkinian](https://www.shipofharkinian.com/) website.

# Preparing and Joining a Multiworld Game

## Generating a Multiworld

If you are joining another person's Multiworld you can skip this step, the host will need your YAML file to generate the game.

Once you have installed the APWorld and created your desired settings file (YAML), ensure the file is inside the Archipelago's `Players` folder along with all other players YAML files (ensure you have the APWorld for each player's games installed), in the Archipelago Launcher select `Generate` this will generate your MultiWorld.  
Once completed go inside your Archipelago Folder's `Output` folder this will have the MultiWorld you just generated which you can upload to the [Archipelago Website](https://archipelago.gg/uploads) once uploaded you can create a room and all your players will be visible in the room, at this point your MultiWorld is ready and the room link can be provided to other players playing.

## How to play Archipelago on Ship of Harkinian

On the title screen select a new file, then on the quest select menu, select Archipelago, then select `Change Connection Info` a box will open where you fill in the connection details for your room,  
Server Address will look like this when using the Archipelago Website: `archipelago.gg:xxxxx` (the X's replaced by a number),  
Slot Name is your name you entered in your YAML file (you can also confirm this on the Archipelago Room), make sure to include any capitals and spaces as these are required.  
You can also toggle on/off Death Link, Trap Link and/or Damage Link here at anytime.

Once you are connected select `Connect and Start Archipelago` after a brief moment you will appear in-game on a new save file, this save file will be linked to your Archipelago slot and will automatically try to connect when loaded, in the event your Server Address number changes you can modify it in the ESC menu on the `Network` -> `Archipelago` tab, there is also a Archipelago Console and Hints Window here if desired.

At this point you are ready to play, there are some additional features below if you wish to use them.

Co-op play on the same slot is available! Just make a save file with the same slot details, and locations will automatically get synced between players.

Anchor multiplayer is also supported, simply join the same room as your friends and you'll be able to see each other running around.  
Check and Item synchronization is handled through Archipelago so single slot coop and parallel multiworld play will function side by side.

Please take a look at the other options inside the ESC menu to tweak your experience. Pretty much every regular SoH enhancement will work perfectly fine within Archipelago saves, including all the trackers, installed graphical mods and QoL enhancements!  
Note that the Seed Settings in the Randomizer tab have no effect when playing AP as the YAML file will override these.

## Updating Ship of Harkinian Archipelago

If you have already played SoH AP with an older version and wish to update, simply download the newer version from the [releases](https://github.com/HarbourMasters/Archipelago-SoH/releases/latest) page, and extract + overwrite all the .zip contents into your existing folder, be sure to also update the APWorld, any settings you had set on the old version will be retained when updating but existing saves may become unusable, only update when you have no active runs.

Take note of the version difference. Our versioning logic goes as follows: x.0.0 and 0.x.0 version differences mean you'll need to update your client as well as the APWorld. 0.0.x version differences are APWorld only updates, and most often you only need to update the .apworld and sometimes your yaml. 

Examples: When your client is version 1.1.0, and you want to update to 1.2.0, that means you'll need to update both your client and your APWorld. When your client version is 1.2.0, and you're updating to 1.2.1, you only need to update the APWorld.

# F.A.Q

## What is Ship of Harkinian (SoH)?

Ship of Harkinian is a fanmade PC port of The Legend of Zelda: Ocarina of Time.  
Due to it being a port, it has access to a ton of enhancements like native widescreen support, higher framerates, built-in randomizer, built-in trackers, and too many optional Quality of Life options to name them all here.  
If you're curious about the specifics, please [Download SoH](https://www.shipofharkinian.com/) and take a look through the ESC menu!

## I haven't played Ocarina of Time before.

We recommend to play Ocarina of Time in vanilla first! Preferably to 100% completion.  
Ship of Harkinian has presets for its enhancements, including one for new players.  
You'll have a much better time in the randomizer when you're familiar with the base game.

## What does randomization do to this game?

Pretty much every item can be randomized: chests, major items, dungeon rewards, shop items, freestanding items, etc.  
There are additional options for the requirements for opening the Rainbow Bridge to Ganon's Castle and for receiving Ganon's Castle Boss Key.  
As well as additional shuffle options like Boss Souls, requiring to be found before the respective boss can be fought.  
Most of these are optional and can be viewed within the `Options Creator` or YAML.

## What is the goal of Ship of Harkinian when randomized?

The standard goal is the same as the vanilla game: find whatever you need to reach and defeat Ganon.  
The requirements of which will depend on chosen settings.

There's an alternative goal in Triforce Hunt, where the player has to find the required amount of pieces and will be automatically warped to the end credits once finding the proper amount of pieces.  
If this is turned on, Ganon's Castle Boss Key will be granted after loading back into the save file if players would like to fight him afterwards.

## Can I play this in co-op with someone else on the same slot?

Yes! It will automatically sync items obtained between everyone that is connected to the same slot.  
This also means you can make a new savefile yourself on a different machine and pick up where you left off!

## Can I play this offline?

Yes, for the most part. When creating the savefile you will need to be connected to a slot. Afterwards, you can play offline.  
Once you connect again, it will automatically sync all the items you've obtained up to that point. Just remember to save properly when playing offline!  
If you're planning on playing a singleplayer Ship of Harkinian seed by yourself, look into generating a randomizer directly in Ship of Harkinian instead for a much easier time.

## Is there a tracker pack?

There are a couple of options for trackers:
- The built in list tracker
- The [Poptracker Pack](https://github.com/Brian0255/ship-of-harkinian-ap-tracker/releases/latest)
- Univeral Tracker (yaml-less support)

## I cant find my settings file

Ensure you have installed the APWorld and restart the Archipelago Launcher if it still doesn’t show.  
You also need to be on minimum AP 0.6.7 or higher, you can update to the latest version of AP [here](https://github.com/ArchipelagoMW/Archipelago/releases/latest)  
The `Options Creator` and YAML game name is `Ship of Harkinian`

## Can I use my settings from the original OOT Archipelago?

SoH Archipelago and OOT Archipealgo are two separate implementations of the same game. This means that the two are not compatible and there are very likely differences between the twos logic. 

SoH Archipelago is focused on providing all (or as many as possible) of the features the standalone SoH randomizer has. If you have any feature requests or ideas that aren't already in SoH's standalone randomizer, we ask that you please request them to the [Upstream SoH github repository](https://github.com/HarbourMasters/Shipwright). After they are added upstream, we can integrate them into Archipelago.

## Where is the options page?

An option page will be available on the archipelago.gg website whenever this gets upstreamed. For now, use the `Options Creator` or the .yaml file to pick your settings.

## Is "X" feature in SoH Archipelago?

If it is not in the `Options Creator` or `.yaml` file it likely has not been added to our Archipelago implementation yet.  
More features will come with future updates.

## Is there Death Link?

Yes, Death Link is not in the `Options Creator` or YAML, it is enabled on the connection screen as a toggle when you enter your room details in SoH Client itself.  
Trap and Damage Links can also be found here.

## I cant open ship from the AP Launcher?

Please be aware that the AP launcher or Slot Name option is just for launching the Ship Client you download when setting up, it will ask for the Ship client when opened.  
If clicking this button does nothing you may of set the wrong file to open, in which case you will need to change a line in the `host.yaml` file in your Archipelago folder.  
Look for the line: `oot_soh_options:` inside the host file and either delete or clear the path from the following lines: `executable_path:` and `soh_settings_folder:`.  
After this restart the AP Launcher and try clicking Ship of Harkinian Client again, it should ask you for the path to your Ship Client download, if the path is correct the Ship Client should load correctly.

## What items from Ship of Harkinian can appear in another player's world?

Every item has a chance to appear in another player's world.  
There are some exceptions depending on settings such as `Dungeons Rewards` being set to `End of Dungeons` will keep them in your game, but if it is set to `Anywhere` they can appear in any players world.

## How many checks are in Ship of Harkinian?

This depends heavily on the player's chosen settings. By default it's around 370 checks and it goes up to around 1600 checks when shuffling everything.

## What do items from other worlds look like in Ship of Harkinian?

Your own items will have the standard Ship of Harkinian models for which item they are, including the "fake" items that are ice traps.    
Items from other games in the MultiWorld will use a custom Archipelago Model that is displayed like the following:
- Progression items will show up as coloured orbs with an arrow beside them.
- Useful items are the same but without the arrow.
- Junk items will appear as a grayed out version of this.
- Traps will be disguised as Progression items!

## I cant open this locked door and the key for it is behind that door?

There is a few instances where this can happen, first if you have the `Skeleton Key` option enabled, this is taken into account by logic and may be required to continue past that door.  
Second if you have the `accessibility` option set to minimal but dont have `skeleton key` enabled, this means anything behind that locked door is not logically required for you to beat the run.  

## Is there an option for no logic?

Yes there is. There is a two step process to allow for generating a no logic seed.

First the `allow_true_no_logic` option needs to be set to `true` in the hosts `host.yaml`. By default it is disabled. Please only enable this if you understand that it will make all locations and regions in this world accessible from sphere 1 logically. It will majorly affect the entire multiworld.
```
oot_soh_options:
  allow_true_no_logic: true
```
Second, in the players `.yaml` options file add this option somewhere to enable it for their world.
```
Ship of Harkinian:
  true_no_logic: true
```
