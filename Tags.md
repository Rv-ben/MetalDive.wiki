# Where to Find
Tags are found in the Top Left of the Inspector Tab, right under the Object Name field.
## Usage
A Tag is a reference word which you can assign to GameObjects. For example, our `Environment` Tag for covers walls and other objects, and our `Enemy` Tag would be applied to non-player-controlled enemy robots.  Power-Ups and other Items the Player may collect could even be tagged as `Power-Up` and `Collectable`, respectively.
# Available Tags
## 1. Environment
This Tag represents items in the background of the level that the Player should not be able to walk through.  These include:
* Walls
* Locked Doors
* Furniture

## 2. Enemy
This Tag represents the enemy in the dungeon. This character will move randomly until the player or the player's attack touches the enemy trigger. Once the trigger is called, the enemy starts following the player.