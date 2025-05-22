## Table of Contents

### Conditions
- [Blocker](#blocker)
- [CheckDayTimeHour](#checkdaytimehour)
- [CountItem](#countitem)
- [CountItemInRegion](#countiteminregion)
- [CountItemInRegionByName](#countiteminregionbyname)
- [DayTimeHour](#daytimehour)
- [FaliureDescription](#faliuredescription)
- [ObjectState](#objectstate)
- [PlayerNearby](#playernearby)
- [RND](#rnd)
- [RequireItem](#requireitem)
- [RequireTrigger](#requiretrigger)
- [RequireWorldChange](#requireworldchange)
- [Int 0](#int-0)
- [False](#false)
- [True](#true)
- [And](#and)
- [If](#if)
- [Get](#get)
- [Compare](#compare)
***
### Effects
- [Activate](#activate)
- [ActivateAgain](#activateagain)
- [ActivateAgainUnlocked](#activateagainunlocked)
- [ActivateNext](#activatenext)
- [EndLevel](#endlevel)
- [EntityDespawn](#entitydespawn)
- [EntitySpawn](#entityspawn)
- [ForceDialog](#forcedialog)
- [GiveItem](#giveitem)
- [GiveXP](#givexp)
- [InvisibleGroupSpawn](#invisiblegroupspawn)
- [MusicPlayLoop](#musicplayloop)
- [MusicPlayStinger](#musicplaystinger)
- [MusicStopLoop](#musicstoploop)
- [NPCAnim](#npcanim)
- [NPCSetFriendly](#npcsetfriendly)
- [ObjectChangeModel](#objectchangemodel)
- [ObjectExplode](#objectexplode)
- [ObjectRemove](#objectremove)
- [ObjectRotate](#objectrotate)
- [ObjectRotateTo](#objectrotateto)
- [ObjectSlide](#objectslide)
- [ObjectSwapModel](#objectswapmodel)
- [ObjectSwapModelTo](#objectswapmodelto)
- [PlatformGoTo](#platformgoto)
- [PlatformNext](#platformnext)
- [PlatformPrev](#platformprev)
- [SetDayTime](#setdaytime)
- [SetFogDistance](#setfogdistance)
- [SoundPlay](#soundplay)
- [TeleportPlayer](#teleportplayer)
- [Trigger](#trigger)
- [TriggerCancel](#triggercancel)
- [TriggerDelayed](#triggerdelayed)
- [VendorChange](#vendorchange)
- [Print](#print)
- [Block](#block)
- [If](#if)
- [Nothing](#nothing)
- [Set](#set)
- [Get](#get)
- [Increment](#increment)
***

# Conditions

## `Blocker`

![image](https://github.com/user-attachments/assets/818a3b5c-773b-496f-bcf0-8afad335677c)
* Description   
Specify a condition that if true will prevent this effect from executing.
* Functionality   
  - `Condition`
The condition that, if true, will prevent this effect from executing.
 
* Use cases
  - TODO

[Back to top](#table-of-contents)

## `CheckDayTimeHour`

![image](https://github.com/user-attachments/assets/8d20e6c5-f5f3-493e-8db9-80cec024d7d1)
* Description   
Checks if the current hour has elapsed. This is preferable to checking [DayTimeHour](#daytimehour) manually, since that may cause the effect to trigger many times.
* Functionality   
  - `Hour`
The hour to check, between 0 and 23.
 
* Use cases
  - Giving the player XP for surviving for a day.
  - Making a shop open at 9am and close at 5pm.
  - Making Mr Whiff walk around the level at certain times of day.

[Back to top](#table-of-contents)

## `CountItem`

![image](https://github.com/user-attachments/assets/57b7a82d-c39a-4ca1-9e68-478075ff22b4)

* Description  
Counts items at given locations.
* Functionality
  - `Amount`  
Set how many items should be counted.
  - `Wear`  
Set the wear of the counted item(s).
  - `Level`  
Set the level of the counted item(s).
  - `Reset`  
Set item parameters to default.
  - `Replace Item`  
Select a different item to be counted.
  - `Where`  
Select where the item(s) should be present in order to be counted.
    - Inventory  
Item(s) should be in the player's inventory to be counted.
    - World  
Item(s) should be placed in the world to be counted.
    - Container  
Item(s) should be placed in a container (i.e. dropped) to be counted.
    - Crafted  
Item(s) should **have been** crafted to be counted.
    - Destroyed  
Item(s) should **have been** destroyed to be counted.
    - Obtained  
Item(s) should **have been** in the player's inventory (presently or otherwise) to be counted.

**N.B.** - Everything between the `Reset` button and `Replace Item` is item-dependent, and allows you to count only items that possess certain stats.

* Use cases
  - Checking if the player has collected a crop of tomatoes.
  - Checking if the player has built/destroyed a radio antenna.
  - Checking if the player has ever crafted a forbidden item.

[Back to top](#table-of-contents)

## `CountItemInRegion`

![image](https://github.com/user-attachments/assets/df79699b-ddf6-4f9a-bf20-22525e59e977)

* Description  
Counts items in a given region.
* Functionality
  - `Amount`  
Set how many items should be counted.
  - `Wear`  
Set the wear of the counted item(s).
  - `Level`  
Set the level of the counted item(s).
  - `Reset`  
Set item parameters to default.
  - `Replace Item`  
Select a different item to be counted.
  - `RegionTag`  
The tag of the region the item(s) should be placed in to be counted.

**N.B.** - Everything between the `Reset` button and `Replace Item` is item-dependent, and allows you to count only items that possess certain stats.

* Use cases
  - Checking if the player has placed a bed in the bedroom, and a bath in the bathroom.
  - Checking if the player has destroyed Mr Whiff's car.
  - Checking where, in the library, the player hid the tome of ancient knowledge.

[Back to top](#table-of-contents)

## `CountItemInRegionByName`

![image](https://github.com/user-attachments/assets/34ad6bbd-2ce6-493d-935f-8e390bf6c93f)

* Description  
Counts an item, by name, in a given region. Useful if you have lots of 'types' of equally valid items.
* Functionality
  - `Name`  
What text should be present in the names of the item.
  - `RegionTag`  
The tag of the region the item should be placed in to be counted.

* Use cases
  - Checking if the player has placed any kind of chair in the dining room.
  - Checking if the player has built a door in the doorway.
  - Checking if the player has destroyed all of the dirt on Mr Whiff's driveway.

[Back to top](#table-of-contents)

## `DayTimeHour`

![image](https://github.com/user-attachments/assets/f0d0140d-12d9-4392-9462-2d247f4f5703)

* Description   
**Prefer to use [CheckDayTimeHour](#checkdaytimehour) instead when possible.**
Returns the current time of day from 0 - 24.

[Back to top](#table-of-contents)

## `FailureDescription`

![image](https://github.com/user-attachments/assets/6f41f79c-fcf2-481b-b01b-fbc0a357c7c3)

* Description  
Provides additional context to the quest log.

![image](https://github.com/user-attachments/assets/2b2af220-b71e-4b0b-a594-65f131e4d267)

See how `FaliureDescription` tells the player what they specifically need to do (left), compared to the default quest log (right).  
To add it to your condition, click the `Op` button next to your current condition and select `FaliureDescription`.

* Functionality
  - `Message`  
The text that will appear next to the quest objective in the quest log.

* Use cases
  - Giving the player more specific instructions in the quest log.
  - Hiding the true nature of your quest from the player.

[Back to top](#table-of-contents)

## `ObjectState`

![image](https://github.com/user-attachments/assets/bbe5bf13-5e11-4555-9092-30ea84cf9679)

* Description  
Used to give custom states to an object (such as a door or chest).

* Functionality
  - `Tag`  
The custom tag.

* Use cases
  - Making a door or chest require a combination lock.

[Back to top](#table-of-contents)

## `PlayerNearby`
 
![image](https://github.com/user-attachments/assets/130eb2ab-b6bb-4f19-a16e-40adc2391547)

* Description  
Checks for the player's distance to the NPC in blocks. Best paired with the [`ForceDialog`](#forcedialog) effect and `Initiate By` `Conditions Satisfied Anywhere` to have the NPC initiate dialogue on the player's behalf.

* Functionality
  - `Within Distance`  
The distance (in blocks) the player must be from the NPC.

* Use cases
  - Making an automated security system where the player trips an alarm.
  - Having Mr Whiff surprise the player by leaping out from behind a bin.

[Back to top](#table-of-contents)

## `RND`

![image](https://github.com/user-attachments/assets/1006b85c-186a-41dc-ae5e-1d5845b68b63)

* Description  
Short for 'random' the `RND` function generates a random number in a given range.

* Functionality
  - `Range`  
The maximum value the random number could be.

* Use cases
  - Adding an element of randomness to a procedural quest.
  - Making something happen at a random time of day.

[Back to top](#table-of-contents)

## `RequireItem`

![image](https://github.com/user-attachments/assets/66188d5c-286f-4935-a370-4843830682a4)

* Description  
Checks for the presence of certain items at a given location.

* Functionality
  - `Amount`  
Set how many item(s) should be counted.
  - `Wear`  
Set the wear of the counted item(s).
  - `Level`  
Set the level of the counted item(s)
  - `Reset`  
Set item parameters to default.
  - `Replace Item`  
Select a different item to be counted.
  - `Where`  
Select where the item(s) should be present in order to be counted.
    - Inventory  
Item(s) should be in the player's inventory to be counted.
    - World  
Item(s) should be placed in the world to be counted.
    - Container  
Item(s) should be placed in a container (i.e. dropped) to be counted.
    - Crafted  
Item(s) should have been crafted to be counted.
    - Destroyed  
Item(s) should have been destroyed to be counted.
    - Obtained  
Item(s) should have been in the player's inventory (presently or otherwise) to be counted.
  - `Keep`  
Toggle whether the item should be consumed by the quest giver, or if the player is allowed to keep the quest item(s).

**N.B.** - Everything between the `Reset` button and `Replace Item` is item-dependent, and allows you to count only items that possess certain stats.

* Use cases
  - Checking if the player has collected the mail from the post office.
  - Checking if the player has dropped the money at the pick up location.

[Back to top](#table-of-contents)

## `RequireTrigger`

![image](https://github.com/user-attachments/assets/e531b355-bba5-4437-9f7a-ad32f7ded0d9)

* Description  
Checks that a trigger has been activated a given number of times.

* Functionality
  - `Tag`  
The trigger tag that should be checked for.
  - `Count`  
How many times should the trigger need to be activated.

* Use cases
  - Checking if the player went snooping from their hotel room in the night.
  - Checking that the player has closed the gate that prevents the dog from escaping.

[Back to top](#table-of-contents)

## `RequireWorldChange`

![image](https://github.com/user-attachments/assets/bc2e6104-0ca3-4dfe-ad04-05b29b6ef8c3)

* Description  
Checks that a given world change has occurred.

* Functionality
  - `Change`  
The change that the condition should check for.
    - `Kill all monsters`  
Kill all monsters tagged with the ID of the action prior to this one (the '[setter](The-Action-Editor-‐-Making-Quests#setters-and-checkers)').

* Use cases
  - Checking if the player has killed enough Oozes to be let into the 'Ooze Slayers' Club'.
  - Ensuring that a hit has been successfully carried out on a given NPC.

[Back to top](#table-of-contents)

## `Int 0`

![image](https://github.com/user-attachments/assets/ca6f478b-deb7-47f2-aac1-f5fbd1b9f781)

* Description  
The default integer value assigned to certain operations. You will likely never need to select this directly.

[Back to top](#table-of-contents)

## `False`

![image](https://github.com/user-attachments/assets/ca6f478b-deb7-47f2-aac1-f5fbd1b9f781)

* Description  
An integer value set to `0`. Outside of testing, you will likely never need to set this directly.

[Back to top](#table-of-contents)

## `True`

![image](https://github.com/user-attachments/assets/7e8be88d-ca85-41fb-b0d5-542223a2924a)

* Description  
An integer value set to `1`. Outside of testing, you will likely never need to set this directly.

[Back to top](#table-of-contents)

## `And`

![image](https://github.com/user-attachments/assets/e03bbaa6-72d9-46ba-96d2-04d94db18197)

* Description  
Used in the [`If`](#if) operation to append multiple requirements.

* Functionality
  - `Condition`  
The condition to be added to the initial operation. This should be swapped for custom script.

* Use cases
  - Adding a series of switched which must be activated before a door will unlock.

[Back to top](#table-of-contents)

## `If`

![image](https://github.com/user-attachments/assets/a2c63f8d-5292-40a1-8308-1cbbefa52aee)

* Description  
Used to select one of two possible operations based on a 0-1 int.

* Functionality
  - `Condition`  
The integer which should be checked.
  - `Then`  
The operation which will complete the `Condition` int is equal to 1.
  - `Else`  
The operation which will complete the `Condition` int is equal to 0.

* Use cases
  - Making a player collect either _pistol bullets_ or _rifle bullets_, based on the weapon they chose earlier.
  - Making a player kill either Oozes or Birds, based on whether or not they sided with the Birdwatcher's Society.

[Back to top](#table-of-contents)

## `Get`

![image](https://github.com/user-attachments/assets/071de334-067f-4e47-8853-86ca0ca6ecb5)

* Description  
Gets a reference to a global variable (set by using the `+` button under the `Globals` tab in the action editor).

* Functionality
  - `Global`  
The name of the global variable which should be checked.

* Use cases
  - Getting a reference for how many quests the player has completed for the mayor.
  - Getting a reference for how much money the player has spent at the gunsmith.

[Back to top](#table-of-contents)

# Compare

![image](https://github.com/user-attachments/assets/9d3adbca-4afc-48b3-93dd-446c57c9fb74)

* Description  
Compares one global variable against another, only executing when a given equality is reached.

* Functionality
  - `Left`  
The equality which should be reached for the condition to activate.
    - `Equal`  
Left and right are exactly the same value.
    - `NotEqual`  
Left and right are not of equal value.
    - `LessThan`  
Left is of lower value than right.
    - `LessThanOrEqual`  
Left is of equal or lower value than right.
    - `GreaterThan`  
Left is of greater value than right.
    - `GreaterThanOrEqual`  
Left is of equal or greater value than right.
  - `Right`
One of the global values you are comparing.
  - `Left`
One of the global values you are comparing.

* Use cases
  - Seeing if the player has helped enough townsfolk to be granted an audience with the mayor.
  - Seeing if the player has eaten all of the rations in the bunker.

[Back to top](#table-of-contents)
***

# Effects

## `Activate`

![image](https://github.com/user-attachments/assets/613dde39-1a72-436b-a249-35f21d0b1b5e)

* Description  
Used to reference a given action in your level.

* Functionality
  - `ID`  
The ID of the action which should be referenced.
  - `How`  
How the referenced action should be affected by this operation.
    - `On`  
If the action has not yet been completed, it is activated. If applicable, it is added to the quest log.
    - `Off`  
The action is deactivated and, if applicable, is removed from the quest log.
    - `Again`  
Even if the action has already been completed, it is activated. If applicable, it is added to the quest log.
    - `Disable`  
The action is deactivated and prevented from being activated again.
    - `Silent`  
If the action has not yet been completed, it is activated. It is **not** added to the quest log.
    - `AgainSilent`  
Even if the action has already been completed, it is activated. It is **not** added to the quest log.

* Use cases
  - Establishing a multiple-choice answer to a question.
  - Making the completion of a quest activate a subsequent quest.

[Back to top](#table-of-contents)

## `ActivateAgain`

![image](https://github.com/user-attachments/assets/43f28bf4-aeb8-4981-93ca-6d7d5e89af7a)

* Description  
Used to activate an action, even if it has already been completed.
* Functionality
    - `Silent`   
If true, the quest is **not** added to the quest log.

* Use cases
  - Making a procedural quest restart after the player completes it.
  - Getting Stinky Eric to repeat quest-relevant dialogue.

[Back to top](#table-of-contents)

## `ActivateAgainUnlocked`

![image](https://github.com/user-attachments/assets/347ceba7-5722-4165-a1e7-64f0c1f8ba04)

* Description  
Used to make a 'locked' item (usually a door) permanently unlock and be infinitely repeatable.
* Functionality
    - `Silent`   
If true, the quest is **not** added to the quest log.

* Use cases
  - Making the second door of a double door also unlock, if the player unlocks one of them.
  - Making a key card unlock all of the doors in an underground facility.

[Back to top](#table-of-contents)

## `ActivateNext`

![image](https://github.com/user-attachments/assets/02e5de95-0448-4271-a4dd-ad7b406f902c)

* Description  
Used to activate the next action in the list.
* Functionality
  - `How`  
How the referenced action should be affected by this operation. See [Activate](#activate) for more information.

[Back to top](#table-of-contents)

## `EndLevel`

![image](https://github.com/user-attachments/assets/a2504897-08e3-40cc-9065-56dd6bb02f9b)

* Description  
Used to end the level. You can designate the subsequent level in the `WORLD` tab under `World Properties`.

[Back to top](#table-of-contents)

## `EntityDespawn`

![image](https://github.com/user-attachments/assets/fefd3c46-0d8b-488e-a04e-cfe7219de0ae)

* Description  
Used to despawn an entity (usually an NPC).

* Functionality
  - `Tag`  
The tag of the entity to despawn.

* Use cases
  - Make a ghostly NPC disappear as they walk behind a column.
  - Make finding an NPC more challenging by removing them from the map, only spawning them in when the player gets close.

[Back to top](#table-of-contents)

## `EntitySpawn`

![image](https://github.com/user-attachments/assets/54891fd5-7f75-477e-b061-4a9e9466b410)

* Description  
Used to spawn, or respawn, an entity (usually an NPC).

* Functionality
  - `Tag`  
The tag of the entity to spawn.

* Use cases
  - Introducing the 'in-law' characters after the player completes the wedding quest.
  - Spawning in Oozes only at the relevant point in the story.

[Back to top](#table-of-contents)

## `ForceDialog`

![image](https://github.com/user-attachments/assets/94caa153-b40b-4150-88ae-5e446968e269)

* Description  
Used to force the player into dialogue (usually used in conjunction with [`PlayerNearby`](#playernearby)). Set the `Initiate By` of said action to `Conditions Satisfied Anywhere` to make this work correctly

* Functionality
  - `Dialog on/off`  
Toggles the activation of the operation. This should usually be set to true.

* Use cases
  - Having the player be caught by a security guard.
  - Having Mr Whiff thank the player as they leave the room.

[Back to top](#table-of-contents)

## `GiveItem`

![image](https://github.com/user-attachments/assets/9966e3ec-fe9e-4505-b9ab-de0bb5df77d6)

* Description  
Used to give the player an item.

* Functionality
  - `Amount`  
Set how many items should be counted.
  - `Wear`  
Set the wear of the counted item(s).
  - `Level`  
Set the level of the counted item(s).
  - `Reset`  
Set item parameters to default.
  - `Replace Item`  
Select a different item to be counted.

**N.B.** - Everything between `Reset` and `Replace Item` is item-dependent, and allows you to count only items that possess certain stats.

* Use cases
  - Paying the player for cleaning Mr Whiff's driveway.
  - Having the mayor give the player the key to the city, after saving the town.

[Back to top](#table-of-contents)

## `GiveXP`

![image](https://github.com/user-attachments/assets/d02951c9-eda1-4cf7-bcc4-93a1f1a9aa24)

* Description  
Used to give the player XP points. XP points can be spent on upgrades such as _increased damage_ or _improved carry capacity _after levelling up.

* Functionality
  - `XP`  
Select the amount of XP the player should be given.

* Use cases
  - Giving the player XP after completing a quest.

[Back to top](#table-of-contents)

## `InvisibleGroupSpawn`

![image](https://github.com/user-attachments/assets/b8ee4f16-1f45-4b48-a8c9-592dc1f7b0b9)

* Description  
Used to spawn a given group in the level, designated as 'invisible'. This is done in the `Group` menu in the tab `FIND | Groups`.

* Functionality
  - Tag  
The tag of the given group.

* Use cases
  - Changing the layout of a room behind the player's back.
  - Having a wandering trader set up a tent at a certain point in the story.

[Back to top](#table-of-contents)

## `MusicPlayLoop`

![image](https://github.com/user-attachments/assets/89d98c9e-bd17-4b9d-8aed-5ce73844672b)

* Description  
Plays music indefinitely - or until [`MusicStopLoop`](#musicstoploop).

* Funtionality
  - `Music`  
Select the music you would like to loop from this menu.

* Use cases
  - Attributing kick-ass fight music to your combat encounters.
  - Giving a sombre ambience to your crypts.

[Back to top](#table-of-contents)

## `MusicPlayStinger`

![image](https://github.com/user-attachments/assets/bd4940ff-8d79-4724-a651-3c3b6029cd81)

* Description  
Plays a short sting of music.

* Funtionality
  - `Music`  
Select the music you would like to play from this menu.

* Use cases
  - Playing a dramatic sting just as the detective reveals the butler did it.
  - Create tension as the player snoops around the abandoned factory.

[Back to top](#table-of-contents)

## `MusicStopLoop`

![image](https://github.com/user-attachments/assets/ae6dd07c-6cb0-4cc9-bff7-fb3d6264d28c)

* Description  
Stops any music started by [`MusicPlayLoop`](#musicplayloop).

[Back to top](#table-of-contents)

## `NPCAnim`

![image](https://github.com/user-attachments/assets/87a28153-6911-4d85-98d7-98f78644009b)

* Description  
Activates an animation or movement on an NPC.

* Functionality
  - Anim  
Sets the animation or movement you want the NPC to perform.
    - `Walk to Marker`  
Makes the NPC walk to the marker with the same `Action ID` as itself.
    - `Work at Marker`  
Not currently in use.
    - `Happy Reaction`  
Not currently in use.
    - `Angry Reaction`  
Not currently in use.
    - `Follow Player`  
Makes the NPC follow the player.
    - `Stop Following Player`  
Makes the NPC stop following the player.
    - `Teleport to Marker`  
Teleports to the NPC to the marker with the same `Action ID` as itself.
    - `Lead Player to Marker`  
Makes the NPC 'lead' the player to the marker with the same `Action ID` as itself. This is equivalent to `Walk to Marker` but the NPC will stop and wait if the player gets too far away.
  - `QuestMarker`
Overwrites the `Action ID` of the quest marker the NPC should look for. Useful if you are already using the default `Action ID` for something else.

* Use cases
  - Having an NPC run to safety before an explosion.
  - Making Mr Whiff show the player to their hotel room.

[Back to top](#table-of-contents)

## `NPCSetFriendly`

![image](https://github.com/user-attachments/assets/99154d40-9d04-46ad-97f0-424de3feedcc)

* Description  
Sets whether an NPC should be hostile to the player or not.

* Functionality
  - `Tag`  
The `Host ID` of the given NPC.
  - `Is Friendly?`  
Toggle the hostility of the NPC. A true value will make the NPC friendly (as are all NPCs by default), where a false value will make the NPC attack the player on sight.

* Use cases
  - Give weight to the player deciding to side with an enemy faction. The good guys now hate you!
  - Making an NPC calm down after a bout of rage.

[Back to top](#table-of-contents)

## `ObjectChangeModel`

![image](https://github.com/user-attachments/assets/5f268c79-1551-44ac-91d1-19c3afab77bd)

* Description  
Changes a given object's model for another, and allows incremental offsets.

* Functionality
  - `Tag`  
The tag of the given object. Note that this will not work on static objects, you will have to click `Convert to interactable` in the objects properties.
  - `Model`  
The model that the given object should change to.
  - `Offset -X`  
Number of blocks the new object should be moved in X space (east/west).
  - `Offset -Y`  
Number of blocks the new object should be moved in Y space (north/south).
  - `Offset -Z`  
Number of blocks the new object should be moved in Z space (up/down).
  - `Offset +X`  
Not currently in use.
  - `Offset +Y`  
Not currently in use.

* Use cases
  - Making a magician change the color of a bottle.
  - Making an object deteriorate over the course of a level.

[Back to top](#table-of-contents)

## `ObjectExplode`

![image](https://github.com/user-attachments/assets/a3d5d5b4-7817-4e35-b017-ae5e42727d54)

* Description  
Makes a given object explode.

* Functionality
  - `Tag`  
The tag of the given object. Note that this will not work on static objects, you will have to click `Convert to interactable` in the objects properties.

* Use cases
  - Making the walls of a house explode before an Ooze invasion.
  - Making a pipe explode if the player overloads the pressure.

[Back to top](#table-of-contents)

## `ObjectRemove`

![image](https://github.com/user-attachments/assets/3db3be87-9295-4ee6-b528-170ea7b35c66)

* Description  
Deletes an object from the world.

* Functionality
  - `Tag`  
The tag of the given object. Note that this will not work on static objects, you will have to click `Convert to interactable` in the objects properties.

* Use cases
  - The player gets burglarized while they are out completing a quest.
  - A blockage is removed from a tunnel.

[Back to top](#table-of-contents)

## `ObjectRotate`

![image](https://github.com/user-attachments/assets/8f07ca56-a6b8-4c21-b500-b76fb1e80d02)

* Description  
Rotates an object up to 360 degrees in a given rotation along a given edge. For doors, use [`ObjectRotateTo`](#objectrotateto).

* Functionality
  - `Tag`  
The tag of the given object. Note that this will not work on static objects, you will have to click `Convert to interactable` in the objects properties.
  - `Hinge`  
Set the edge along which the object should rotate.
    - `+x`  
The object rotates along the positive X edge (westernmost, locally).
    - `+y`  
The object rotates along the positive Y edge (southernmost, locally).
    - `-x`  
The object rotates along the negative X edge (easternmost, locally).
    - `-y`  
The object rotates along the negative Y edge (northernmost, locally).
  - `Type`  
Set the direction along which the object should rotate.
    - `Clockwise`  
The object rotates clockwise.
    - `CounterClockwise`  
The object rotates counter-clockwise.
    - `Push`  
The object rotates away from the player, based on the angle of interaction.
    - `Pull`  
The object rotates towards the player, based on the angle of interaction.

* Use cases
  - Making the player angle statues for a puzzle.
  - Allowing the player to fiddle with valves in a pump room.

[Back to top](#table-of-contents)

## `ObjectRotateTo`

![image](https://github.com/user-attachments/assets/27520de4-f5fb-426f-8dfe-efeff1a93533)

* Description  
Rotates an object in a given rotation along a given edge to either an 'open' or 'closed' state.

  - `Tag`  
The tag of the given object. Note that this will not work on static objects, you will have to click `Convert to interactable` in the objects properties.
  - `Hinge`  
Set the edge along which the object should rotate.
    - `+x`  
The object rotates along the positive X edge (right).
    - `+y`  
The object rotates along the positive Y edge (back).
    - `-x`  
The object rotates along the negative X edge (left).
    - `-y`  
The object rotates along the negative Y edge (forward).
  - `Type`  
Set the direction along which the object should rotate.
    - `Clockwise`  
The object rotates clockwise.
    - `CounterClockwise`  
The object rotates counter-clockwise.
    - `Push`  
The object rotates away from the player, based on the angle of interaction.
    - `Pull`  
The object rotates towards the player, based on the angle of interaction.
  - `State`  
An integer where `0` equals closed and `1` equals open.

* Use cases
  - Secret bookcases, etc.
  - Making a floor panel open and close depending on the position of a nearby lever.

[Back to top](#table-of-contents)

## `ObjectSlide`

![image](https://github.com/user-attachments/assets/28a3025c-852f-487c-97a0-49cf822920a8)

* Description  
Slides an object along a distance of its own length in a given direction.

* Functionality
  - `Tag`  
The tag of the given object.  Note that this will not work on static objects, you will have to click `Convert to interactable` in the objects properties.
  - `Type`  
The direction along which the object should slide.
    - `+x`  
The object slides in the positive X direction (right).
    - `+y`  
The object slides in the positive Y direction (back).
    - `+z`  
The object slides in the positive Z direction (up).
    - `-x`  
The object slides in the negative X direction (left).
    - `-y`  
The object slides in the negative Y direction (forward).
    - `-z`  
The object slides in the negative Z direction (down).

* Use cases
  - Making a haunted statue slowly edge towards something.
  - Making a flag gradually raise up a flagpole.

[Back to top](#table-of-contents)

## `ObjectSlideTo`

![image](https://github.com/user-attachments/assets/10381fd6-11aa-445f-8f7d-6c2539b7cd18)

* Description  
Slides an object along a distance of its own length in a given direction to either an 'open' or 'closed' state.

  - `Tag`  
The tag of the given object.  Note that this will not work on static objects, you will have to click `Convert to interactable` in the objects properties.
  - `Type`  
The direction along which the object should slide.
    - `+x`  
The object slides in the positive X direction (right).
    - `+y`  
The object slides in the positive Y direction (back).
    - `+z`  
The object slides in the positive Z direction (up).
    - `-x`  
The object slides in the negative X direction (left).
    - `-y`  
The object slides in the negative Y direction (forward).
    - `-z`  
The object slides in the negative Z direction (down).
  - `State`  
An integer where `0` equals closed and `1` equals open.

* Use cases
  - Making a secret base entrance behind two sliding boulders.
  - Having a hidden lever come out from the floor.

[Back to top](#table-of-contents)

## `ObjectSwapModel`

![image](https://github.com/user-attachments/assets/c81b47d9-aad0-4ad1-9acc-5c365f4a5026)

* Description  
Not currently in use. Please use [`ObjectChangeModel`](#objectchangemodel).

[Back to top](#table-of-contents)

## `ObjectSwapModelTo`

![image](https://github.com/user-attachments/assets/a44906e0-0c58-4ee2-bbe2-c56741599235)

* Description  
Not currently in use. Please use [`ObjectChangeModel`](#objectchangemodel).

[Back to top](#table-of-contents)

## `PlatformGoTo`

![image](https://github.com/user-attachments/assets/56a09571-025c-4302-9748-c251dd8c2fe2)

* Description  
Moves a platform entity to a designated quest marker index (specified with a comma-separated list in the `Behaviour` box of your platform's properties).

* Functionality
  - `Tag`  
The tag of the given platform entity.
  - `Index`  
The index of the quest marker the platform should move to. For example, if your platform's `Behaviour` box contains "qm1,qm2,qm3,qm4", setting the index to `0` would move the platform to the location of qm1, whereas an index of `2` would move it to the location of qm3.

* Use cases
  - Making a working lift where the player can select floors from a list of buttons.
  - Creating a 'ferryman' NPC who can take the player to specific ports around your level.

[Back to top](#table-of-contents)

## `PlatformNext`

![image](https://github.com/user-attachments/assets/8c5c13e5-6e81-44e3-8e3c-71123a253240)

* Description  
If possible, moves the platform to the next quest marker (specified with a comma-separated list in the `Behaviour` box of your platform's properties).

* Functionality
  - `Tag`  
The tag of the given platform entity.

[Back to top](#table-of-contents)

## `PlatformPrev`

![image](https://github.com/user-attachments/assets/ad1285ac-1ca6-468c-8530-663c88522495)

* Description  
If possible, moves the platform to the previous quest marker (specified with a comma-separated list in the `Behaviour` box of your platform's properties).

* Functionality
  - `Tag`  
The tag of the given platform entity.

[Back to top](#table-of-contents)

## `SetDayTime`

![image](https://github.com/user-attachments/assets/018423f3-8e6c-4bda-8244-0bde3f8c8991)

* Description  
Set a time of day to smoothly interpolate to, at a given speed.

* Functionality
  - `Hour`  
Set the time of day 0 - 24.
  - `Advance`  
How quickly the day/night cycle should continue to advance **after** it reaches the specified time (default is 0.2).
  - `Orientation`  
The angle of the sun and the moon relative to your level.
  - `Transition`  
The speed of the transition to the new specified time (in degrees per second).

* Use cases
  - Making a useable bed that the player can sleep in to advance the time of day.
  - Making your level take place over only one day, advancing the time only at certain points.

[Back to top](#table-of-contents)

## `SetFogDistance`

![image](https://github.com/user-attachments/assets/42b1a0c7-656c-4e00-9df3-0c2c8fecfa98)

* Description  
Set the thickness of the world fog.

* Functionality
  - `Distance`  
Set the distance, from the player, at which the fog should be drawn in.

* Use cases
  - Giving your graveyard some serious ambience.
  - Making the fog roll in over the course of your level to signify an approaching evil.

[Back to top](#table-of-contents)

## `SoundPlay`

![image](https://github.com/user-attachments/assets/e9a5a152-2d10-4c97-a704-557b7b4f1b42)

* Description  
Play a sound.
* Functionality
  - `Sound`  
The sound to play.
  - `Volume`  
The volume to play the sound at, from 0 to 1.

[Back to top](#table-of-contents)

## `TeleportPlayer`

![image](https://github.com/user-attachments/assets/21124168-285b-47a6-82aa-3d941fe85fcf)

* Description  
Teleports the player to the quest marker with the same `Action ID` as itself.

* Functionality
  - `QuestMarker`  
Overwrites the `Action ID` of the quest marker the player should teleport to. Useful if you are already using the default `Action ID` for something else.

* Use cases
  - Disorientating the player by moving them around a maze-like level.
  - Having the player be "captured" by an evil wizard, who locks them in a tower.

[Back to top](#table-of-contents)

## `Trigger`

![image](https://github.com/user-attachments/assets/2c5851b7-a3d7-467d-8805-c3961f599cbb)

* Description  
Activates a trigger, usually in the `TriggerHost`. Useful in advanced quest structures.

* Functionality
  - `Action ID`  
The Action ID of the action that contains the trigger.

* Use cases
  - Unlocking the cell doors when the player hits the override button in the warden's office.
  - Setting a mob of NPCs to attend a meeting at the town hall.

[Back to top](#table-of-contents)

## `TriggerCancel`

![image](https://github.com/user-attachments/assets/f9b43a1c-e8c0-447f-a953-e69aff86ca92)

* Description  
Used to cancel an impending trigger, activated by [`TriggerDelayed`](#triggerdelayed).

* Functionality
  - `Action ID`  
The Action ID of the action that contains the trigger.

* Use cases
  - The player successfully disarmed the bomb.
  - Allowing the player to step out of a lift before the doors close.

[Back to top](#table-of-contents)

## `TriggerDelayed`

![image](https://github.com/user-attachments/assets/874c6b1b-d801-4b0e-97b5-bde1e1a0ea25)

* Description  
Used to activate a trigger after a given number of seconds.

* Functionality
  - `Action ID`  
The Action ID of the action that contains the trigger.
  - `Seconds`  
Set the length of time the game should wait before activating the trigger.

* Use cases
  - Arming a bomb that the player must disarm or run away from.
  - Giving the player a time limit to complete an obstacle course.

[Back to top](#table-of-contents)

## `VendorChange`

![image](https://github.com/user-attachments/assets/8199a8ad-110b-4dfb-a055-770c3a7837ac)

* Description  
Add or change the price of an object that a vendor is selling.
* Functionality
  - `Host ID`  
The Host ID of the vendor to change.
  - `Item`  
The item to add or change.
  - `Value`  
The new price of the item.

## `Print`

![image](https://github.com/user-attachments/assets/73f55fe1-9f50-4f1a-b18e-5670604bc53c)

* Description  
Prints a message to the screen. Useful for testing.

* Functionality
  - `Message`  
The text that should be printed to the screen.

[Back to top](#table-of-contents)

## `Block`

![image](https://github.com/user-attachments/assets/69b2e510-cbde-44d7-bdd1-c592250d4eb5)

* Description  
A single operation which can contain a block of operations. Useful for keeping your workflow clean when making an action that contains lots of effects.

* Functionality
  - `Nothing | Op`  
The `Op` button next to `Nothing` allows you to select an operation to be included in the block.

[Back to top](#table-of-contents)

## `If`

![image](https://github.com/user-attachments/assets/ab8bf7bf-aa52-40d1-944b-1330348f8063)

* Description  
Allows you to select one of two operations based on a true or false value.

* Functionality
  - `Condition`  
The true or false value against which the operation is chosen.
  - `Nothing | Op`  
The `Op` button next to `Nothing` allows you to select an operation to be included in the statement. Note that the top operation will activate if `Condition` is true, and the bottom operation will activate if the `Condition` is false.

[Back to top](#table-of-contents)

## `Nothing`

![image](https://github.com/user-attachments/assets/9c7003e6-f082-4ffa-ae4c-2fa49a17de3d)

* Description  
Does nothing until replaced by another operation. Useful if you want your [`If`](#if) statement to not have an `else`.

[Back to top](#table-of-contents)

## `Set`

![image](https://github.com/user-attachments/assets/f340029e-edca-4dd4-9e6b-74dd3378db5c)

* Description  
Used to set a global variable to a given value (set by using the `+` button under the `Globals` tab in the action editor).

* Functionality
  - `Global`  
The variable of which you are setting the value.
  - `Value`  
The new value of the global variable.

[Back to top](#table-of-contents)

## `Get`

![image](https://github.com/user-attachments/assets/584b0b0a-a4ee-4b64-ab13-d5db4cf37009)

* Description  
Used to get the value of a global variable (set by using the `+` button under the `Globals` tab in the action editor).

* Functionality
  - `Global`  
The variable of which you are getting the value of.

[Back to top](#table-of-contents)

## `Increment`

![image](https://github.com/user-attachments/assets/bb468a8d-5f9f-4389-a6d1-73fb9ee55a2a)

* Description  
Used to increment (add to) the value of a global variable (set by using the `+` button under the `Globals` tab in the action editor).

* Functionality
  - `Global`  
The variable of which you are incrementing.
  - `Increment`  
The amount you are adding to the global variable.

[Back to top](#table-of-contents)