As noted, our initial gameplay goal is sp / coop ("adventuring with friends").

# Single Player

Every world can be played as single player.

We will provide at least 3 difficulty levels, which affect a range of variables (hit points, speeds etc).
When an LD specifies e.g. hitpoints, they do so for "normal" difficulty, the game then on the fly adjust by e.g. +-20% for easy/hard.

Most of the gameplay is determined by the map.

A map may have a "win condition" which is clearly stated as part of the map description. This may be:
- Open ended.
- Finish main quest.
- Beat boss.
- Kill N monsters.
- Amass N of resource.
- Build/craft specific item.
etc. 

Maps may have multiple win conditions (reaching any of them triggers map end).

Players may override win conditions, if they wish to experiment playing a map in a different way.

# Cooperative

Would typically be easier than SP since not all monsters are focused exclusively on you and you can attack them together.
Then again, resources must be shared.

There is no fundamental difference with SP, a savegame started in SP may be continued with a friend, and then finally finished in SP again.

By default, all world resources and quest progress (see below) are shared between all players, except what is in personal inventory.

Co-op difficulty is relative to SP such that each extra player above SP raises the difficulty by half of a difficulty level. So if hard mode is +20% on a stat, then normal mode with 4 players is 3 extra players at half of 20% each, thus +30% total.

Flags:

* Friendly fire. This is by default on, as it is seen as part of gameplay fun to be a bit careful when fighting together with others. Players wishing a more casual experience may turn this off.

* Sharing. This is by default on, meaning any item dropped/created or chest made can be accessed by all other players equally. Turn this off, and you get what is essentially "Competitive SP", a mode where the goal is to see who can be fastest in advancing in the world. This works best on maps where there is a win condition (see above) to be made that triggers map end. Quest progress is not shared, i.e. if an NPC requires you to deliver N materials, each player must do so individually. The game over screen will note which player triggered the map end, and also a "score" for each player.


# Competitive.

Our focus is initially not on PvP, though sharing=off/friendly-fire=on gets us most of the way there. All we need to provide is a win condition of "kill N other players" and we have basic deathmatch, and we can have maps specializing in this form of play. We would need items or chests with an auto respawn timer also.

We may provide that out of the box for people wishing to have fun with friends, but this is missing a lot of things for truly competitive play, such as a cheat-aware multiplayer architecture (see discussion in https://github.com/aardappel/matvoxels/issues/44), dedicated servers, lobbies, teams, and other things. This would be a specific effort separate from basic coop play that we may or may not go for.
