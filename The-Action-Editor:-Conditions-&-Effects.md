## Table of Contents

### Conditions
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
- [TeleportPlayer](#teleportplayer)
- [Trigger](#trigger)
- [TriggerCancel](#triggercancel)
- [TriggerDelayed](#triggerdelayed)
- [Print]
- [Block]
- [If]
- [Nothing]
- [Set]
- [Get]
- [Increment]
***

# Conditions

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
**For use with the [Compare](#compare) function.** Returns the current time of day from 0 - 23. Useful if you want something to happen at a certain time of day.

* Use cases
  - Giving the player XP for surviving for a day.
  - Making a shop open at 9am and close at 5pm.
  - Making Mr Whiff walk around the level at certain times of day.

[Back to top](#table-of-contents)

## `FaliureDescription`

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

![image](https://github.com/user-attachments/assets/1d623814-d3d8-4d7e-85c6-cc7ddcd07624)

* Description  
Used to activate an action, even if it has already been completed.

* Use cases
  - Making a procedural quest restart after the player completes it.
  - Getting Stinky Eric to repeat quest-relevant dialogue.

[Back to top](#table-of-contents)

## `ActivateAgainUnlocked`

![image](https://github.com/user-attachments/assets/884eb265-3c07-410d-b03d-d33d61d239fa)

* Description  
Used to make a 'locked' item (usually a door) permanently unlock and be infinitely repeatable.

* Use cases
  - Making the second door of a double door also unlock, if the player unlocks one of them.
  - Making a key card unlock all of the doors in an underground facility.

[Back to top](#table-of-contents)

## `ActivateNext`

![image](https://github.com/user-attachments/assets/8ecde91d-87a0-4c10-b277-cbb598e6ea77)

* Description  
Used to activate the next action in the list. Added to an action by default if no other conditions are specified.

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