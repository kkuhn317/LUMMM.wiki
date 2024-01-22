# Creating a Level

Open the project in Unity to get started.

FIRST, Go into Assets > Scenes > Levels and copy+paste the scene named "TEMPLATE" (select it and press ctrl + d). A new scene named "TEMPLATE 1" should be created. Double click that new scene to open it.

## About the Objects In the Template
On the left side is your object list. Here is what some of these objects do:
- GameManager: Manages a lot of properties about the level and contains all the UI elements. (DO NOT REMOVE)
- Mario: The player. Do not change his properties except for his position of course.
- Tiles: Where the ground and some decoration is located.
   - Background: The deco that the player cannot touch.
   - Foreground: Solid blocks that objects can collide with.
- Background Image: The image that sits behind all the other objects that has far away background elements. You can change the image or add more of these to your level.
- Secret room bg: example of how to set another background for a different part of the level.
- Main Camera: The camera. It contains a Camera Follow script that determines how it follows the player, and 1 or more Camera Bounds scripts that determine the areas that the camera can be in.
- Invis wall: A block that the player can collide with but is invisible.
- Death Barrier: You instantly die when you touch it, and other stuff can get destroyed also.
- FadeInOut: Used to make the screen fade to black for a second while changing scenes
- Black Fade: Used to make the screen fade to black while going in a door.
- EventSystem: UI stuff, DONT TOUCH!
- Music: Holds the song used in the level. If the song keeps playing when it shouldn't be, check if it is set as the Music parameter in the Game Manager.
- Flag Pole: Touch this to win the level!

The other objects are things like enemies, blocks, and other objects in the level.

## Selecting and Moving Objects
First, select the object(s) you want to move. This can by clicking it (might take a few tries), dragging a box around it (sometimes works better), or choosing it in the object list on the left.
Next, choose the arrows button on the top left of the scene view (or press the W key)

![image](https://github.com/kkuhn317/LUMMM/assets/55213985/bbb132b1-d1b6-4750-a6d5-6e08837193d6)

Now you will see red and green arrows and a small blue box in the middle. Dragging an arrow moves the object in that direction, and dragging the blue box moves it anywhere you want.

![image](https://github.com/kkuhn317/LUMMM/assets/55213985/c537fa83-3412-4ff0-95a1-fca2042be61a)

To delete an object, just select it and press the delete key.

## Placing New Objects

On the bottom of your screen, you will see a file explorer. Navigate to `Assets > Prefabs`. You should see a list of objects like this: 

![image](https://github.com/kkuhn317/LUMMM/assets/55213985/30cc3a32-aa4d-41fa-b629-65ea7d70e268)

There are more objects in the folders as well. 

Drag an object from the list into the level and place it wherever you like. It's that easy!

## Modifying objects

First, select an object you would like to modify. On the right side, you will see a window with a lot of properties about that object. This is called the `Inspector`:

![image](https://github.com/kkuhn317/LUMMM/assets/55213985/230c02b3-1d9a-402b-af9b-4d8939f68fa2)

Scroll down until you see a section that looks like a script (will usually have icon that's a paper with a # symbol in it):

![image](https://github.com/kkuhn317/LUMMM/assets/55213985/b8139dee-5084-4c8a-94ae-15c1c3902b5e)

Now you can change what you like. To help you out, here are two examples of changing objects.

### Example 1: Question Block

I want to set what a question block spawns. In the "Spawnable Items" section, I will click the little plus button to add an object. Now I drag an object from the prefabs folder on the bottom into that slot. For example, I want to put a mushroom in the block. I navigate on the bottom to `Assets > Prefabs > Powerups`:

![image](https://github.com/kkuhn317/LUMMM/assets/55213985/d350e9b5-0690-4189-9da7-c005a43b3a03)

At this point, the inspector goes away! How do we prevent this? You can check a little lock icon on the top right of the inspector to make it never disappear:

![image](https://github.com/kkuhn317/LUMMM/assets/55213985/c9581fc9-ab9e-442e-976a-59ca05648057)

Now that we can see the property again, we can drag the mushroom object into that box that says `None (Game Object)`. It will look like this now:

![image](https://github.com/kkuhn317/LUMMM/assets/55213985/b1c071ba-0b99-4bb0-a0d5-88d099040355)

Now the mushroom is inside the block! Try putting enemies or other things in the block. Most objects should work!

### Example 2: Modifying an Enemy/Item

In this example I will modify some properties about a Goomba.

I select the Goomba and look in the inspector to find its properties. I see a "Goomba" script that has many many properties in it. Do not be worried about all the options, I will tell you what the most important ones are for. These properties are in many of the movable objects.

- `Moving Left`: If the object moves left (checked) or right (unchecked)
- `Velocity`: Speed of the object. It should have some x velocity to start if you want it to move horizontally.
- `Gravity`: How fast the object falls down.
- `Floor/Wall Mask`: What layers the object collides with. You can add "Player" to the wall mask to make the object bounce off the player.
- `Dont Fall Off Ledges`: If turned on, it will turn around when it reaches a ledge (like a red Koopa)
- `Flip Object`: should the object sprite flip when it moves the other direction? (usually don't need to change)
- `Carryable`: Can the object be carried?
- `Movement`: How does the object move? You can set this to Still to make it not move!
- `Can Be Fireballed`: Can Mario's fireballs kill it?

## Adding/Removing Tiles

Go to Window > 2D > Tile Palette:

![image](https://github.com/kkuhn317/LUMMM/assets/55213985/7e2ae9a1-87bf-41e2-b76b-293d567cb72b)

It might take a while to load, so be patient. Once it loads, it should look like this: 

![image](https://github.com/kkuhn317/LUMMM/assets/55213985/b96dc8ff-51b3-4c39-a176-2b01650ddc18)

DO NOT ADD ANY OBJECTS LIKE ENEMIES, QUESTION BLOCKS, OR ITEMS IN THIS WAY. ALL TILES PLACED WILL NOT DO ANYTHING.

You can select the active tilemap using the dropdown. Foreground objects can be collided by Mario.

![image](https://github.com/kkuhn317/LUMMM/assets/55213985/ce3c9dbb-df0e-4ddc-9458-38ca552247dd)

You can also set the palette using this dropdown:

![image](https://github.com/kkuhn317/LUMMM/assets/55213985/e197a6ea-e58d-42ef-88d8-ce5ee8d9a419)

*MAKE SURE EDIT MODE IS NOT ON!! PLEASE DO NOT EDIT THE PALETTES!*

![image](https://github.com/kkuhn317/LUMMM/assets/55213985/bc032fb6-1d2c-46ae-adf5-1ecbfd9d7801)

To place tiles, click on the tile you want to place, then click where you want to place it.

To remove tiles, select the eraser and then click the tiles you want to remove: 

![image](https://github.com/kkuhn317/LUMMM/assets/55213985/f2b5cc72-8139-4dc1-b1c3-637b8179cd75)

You might get stuck in tile placement mode. To get out, select an object and then click one of these buttons on the top left of the level window:

![image](https://github.com/kkuhn317/LUMMM/assets/55213985/d95f016b-5773-4723-9995-17dda5ae7122)

## Editing Level Properties

If you select the Game Manager, you should see a script in the inspector with a lot of properties about the level. Here are the main things you can change about the level:
- Starting Time: How much time you get in the level
- Rank Conditions: How many points you need for each rank

To set the level name in the pause menu, Please do the following:

1. Navigate inside the GameManager to find this object called "Current level Text":

![image](https://github.com/kkuhn317/LUMMM/assets/55213985/282ca576-87d3-49d6-a0a8-41d09f90abbb)

In the inspector, change the text to what you want:

![image](https://github.com/kkuhn317/LUMMM/assets/55213985/6a2657eb-94fa-4a49-9baf-d32b99fca4f0)


Hopefully this helps you figure out how to make your own levels! If you have questions, please ask in the Discord server: https://discord.gg/tRea9ew86J