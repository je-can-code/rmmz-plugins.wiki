# JABS Home
```
J-ABS.js
```

[Direct link to the code](https://github.com/je-can-code/rmmz/blob/master/test-bed/js/plugins/J-ABS.js)

---
![gigashock](./images/gigashock.png)

---
## Non-developer Overview
Using this engine will enable you, the RPG Maker MZ dev, to create a game where battles take place in real-time on the map between the player (with their allies if they wish) and the enemy. Interactions between enemies are by-design expected to be fast paced, no more than 5-10 seconds at most, allowing for development of zelda-like games from the SNES era.

---
## Developer Overview
JABS is a complex and ridiculously long chunk of code that allows users to build ABS games in RPG Maker MZ. There are a whole slew of various features built into the engine that leverage the `J-Base` plugin. The underlying concept is that each event that the user wants to become an enemy becomes bound to a `JABS_Battler` class that links a `Game_CharacterBase` (such as `Game_Event` or `Game_Player`) to a corresponding instance of the `Game_Battler` (such as `Game_Actor` or `Game_Enemy`). Much of the logic lives inside of the `JABS_Battler` class, though the puppet-master that controls all AI on the map is the static class of `JABS_AiManager`. In addition to that, the `Game_BattleMap` class was built to support the management of the orchestration of communication between the engine and the RM system, such as enable/disabling it, refreshing the sprites, deleting events, etc.

---
## JABS Documentation
See below for various links that will spell out the finer details of the functionality, like what the innumerable tags each do, or what the mapping is, or how to build a skill, etc.
- [High-level Overview of how to use this plugin.](./JABS_GeneralProcess)
- [What buttons do what?](./JABS_InputMapping)
- [Glossary of [note]tags.](./JABS_NoteGlossary)
- [Did you say enemy AI?](./JABS_EnemyAi)
- [I heard you changed how regeneration works...](./JABS_Regeneration)

---
## JABS Extensions
JABS is a pretty big engine that does a lot of things, but it doesn't do everything! Sometimes, there was additional functionality that I thought was nice, but maybe not everyone wants it baked into the engine directly, so I made additional plugins for it. Here are a list of those additional plugins and what they do:
- [The Action Keys](./JABS_ActionKeys)
- [Ally AI](./JABS_AllyAi)
- [Diagonal Refinement](./JABS_Diagonals)