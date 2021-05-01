# High-level Overview of how to use

In order to get this working, of course the easiest way is to simply download the test project including this plugin, and expand from there. If this isn't what you want to do, you are free to download the individual plugin code itself and add it to your own project.

In either case, in order to get this working on a brand new map, you'll need to follow the same general steps:
- create events on the map that will represent your enemy battlers.
- add tags in the form of comments to define who the enemy is.
- ensure there is an enemy in the database that maps to the ID you provided in the event.
- configure the enemy with the necessary notes and skills to perform as you desire.
- configure the skills available to be mapped to action events on the `ActionMap`.
- configure the equipment for the player to map to skills that are mapped to action events.