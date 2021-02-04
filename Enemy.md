# Model
Enemy shares the same model as players. It might be a good idea to change the color to help the enemy stick out.
# Behavior
The enemy moves around the area randomly. Once the player or the player's attack touches the enemy's trigger, the enemy starts following the player. Then when the distance is close enough, the enemy stops following the player.
# How to Build
## 1. Create Enemy
#### This object will represent the enemy in the game.
* Navigate to Assets/Models/Characters/Base/MESH and drag-and-drop R31 into the Scene. The model will appear on the Hierarchy.
* On the Inspector window, Change the name from R31 to Enemy and change Tag from Untagged to Enemy. Add an Enemy tag if it's not on the list. 
* Change Enemy scale accordingly. 
* Move to the Project window and navigate to Assets/Entities and drag-and-drop EnemyMovement.cs into Enemy Inspector window.
## 2. Create Enemy Trigger
#### This is an invisible object. Centered by the enemy and moves along with it. Acts as a sensor to trigger the enemy to start following the player.
* Move to the Hierarchy window and right-click on Enemy then select Create Empty.
* Under the Inspector window, change the object name from GameObject to Enemy Trigger.
* On the Project window, navigate to Assets/Entities and drag-and-drop EnemyTrigger.cs into Enemy Trigger Inspector window.
* Under Inspector EnemyTrigger(Script) tab, click + button in the Stay (Collider) box. From the dropdown, change UnityEventCallState from Off to Runtime Only.
* Drag-and-drop enemy object from Hierarchy into None (Object) box.
* Dropdown a list and change from No Function to EnemyMovement -> FollowPlayer.
## 3. Create Target Object
#### This is an invisible object. Randomly moves in the area and Enemy moves towards this object.
* Move to the Hierarchy window and right-click on an empty area then select Create Empty.
* Under the Inspector window, change the object name from GameObject to Target.