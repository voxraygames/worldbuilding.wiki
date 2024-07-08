See also [[Action Editor]]

# Using quest marker entities

When designing a quest, you may want to indicate a location to the player.

You can do this by placing a quest marker where you want the player to go. For example, a quest marker is placed near this pile of stones to indicate to the player where they can look to mine stones.

![mine stones](https://github.com/aardappel/matvoxels/assets/1245315/2fafe442-1c54-4c3d-99f2-64cd5f9ec05f)

To attach this quest marker to a quest, make sure that the ID of quest marker is the same as the quest. You can tell if this is done correctly because the quest marker's tooltip will have the name of your quest.

![quest marker tooltip](https://github.com/aardappel/matvoxels/assets/1245315/e88e08d8-b9fa-41cc-a681-3487c2078275)

See here that action ID of the quest and the quest marker are both "mine stone".

![mine stone action id](https://github.com/aardappel/matvoxels/assets/1245315/430b4025-09e9-4bc9-8c40-80c718e9a6b4)

# Using monsters as quest markers

Sometimes you want the player to mark one or more monster as quest targets. You can do this the same way as with the quest marker entities. For example, here we mark the pig with the action ID "killpigs", which is also the ID for the quest.

![monster action id](https://github.com/aardappel/matvoxels/assets/1245315/ab155ad3-2441-470c-86c1-1a82e8353af4)

# Using a quest marker for NPC navigation

A quest marker can also be used to indicate where an NPC should walk to. This is set in the same way as a quest location, but instead you mark the action with the "Walk to Marker" NPC animation.

![npc walk to marker](https://github.com/aardappel/matvoxels/assets/1245315/8af995c8-3a44-4784-bc2f-37a1d1bf7d02)

Take a look at `dev/npc_navigation_test.world` for some examples