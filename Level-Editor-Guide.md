# The Level Editor Guide

The [Level Editor](https://codecombat.com/editor/level) is one of CodeCombat’s key editors, along with the [Thang Editor](https://codecombat.com/editor/thang). All of the levels featured in the campaign are built using the level editor. This guide will give you a brief introduction on the interface and some of the important features of it.

## Creating a Level

1. To begin, access the level editor through the following URL: https://codecombat.com/editor/level. The user interface is as follows
<img width="1920" height="1045" alt="image" src="https://github.com/user-attachments/assets/81f1bf6f-eab4-4d09-9864-dcfce9d9d517" />

2. Press “Create Level”, and enter a name for your new level. Please note that level names must be unique, hence duplicates are not accepted. Finally, confirm the creation of the level.
3. If successful, you should be redirected to the editor for your new level!

## The UI

The interface for the level is overwhelming at first, but will be easier to handle as time goes on. At the top, there are multiple tabs, including the one highlighted by default (“Thangs”) You can switch between these tabs to alter the various elements of the level. Let’s start with our first tab, the Thangs.

### Thangs

The Thangs tab is where you do most of the work, including placing objects, heroes, enemies, designing the level environment, and also editing the script for the level through the Referee object. Thangs are essentially “objects”, and are an integral part of any level in CodeCombat.
<img width="1380" height="794" alt="image" src="https://github.com/user-attachments/assets/ef9f68d1-1ed2-46a1-8d50-9ae739435722" />


Here’s a list of the functions of some elements in the main Thangs tab

* Top Left: Hamburger button. When you place objects/thangs inside the editor, you will be able to access the list of all objects. Double-clicking an object sends you to the editor for the specific thang.
* Center: Generate Terrain. Press this to select from a variety of presets to build the level from, including from dungeon to glacier worlds. This is recommended if you’re not sure about how to build the terrain for these levels
* Right: Add Thangs Tab. This is a library of placeable objects. We will go in depth when covering basic level creation later. You can also search for specific thang names.

### Thangs (Internal Thang Editor)

To access this section, place any thang. For the best experience, generate a random small terrain, and then place a unit, such as an “Archer” or “Ogre”. Then, double-click on that unit to open up the internal thang-specific editor. You should see something like the following
<img width="3000" height="1448" alt="image" src="https://github.com/user-attachments/assets/20bdca52-68d7-47b1-ad2d-1b17c05c4010" />

In the left are the list of “Components”, and on the right, you can see the specific parameters for each component, if there are any. For most units(which have health, attack, etc.), there are alliance.Allied (for selecting alliances), combat.Attackable (for health), and movement.Moves (for speed). Press any of them, and you will be redirected to the respective component. There, you can modify these parameters for your liking.

### Scripts

The next tab is the scripts tab. You can go to this by going to “Back to All Thangs”, and then selecting the 2nd tab at the top. This is generally for the more advanced artisans, but you can edit world camera boundaries, music, etc. In addition, you can “add” scripts to choreograph things like narration, camera movement, and even playback! For the best learning experience, it is best to visit levels that have these, such as the early dungeon levels.
### Settings

For the casual level editor, the settings tab is the second-most used tab next to the main thangs tab. This is where you will edit everything from level name to the hints guide. Here’s a basic rundown of what you can do here:

* Name: Edit the level name
* Description: Edit the description, which you see in the main campaign view.
* Loading Tip: Edit the loading tip, which you see when loading the level.
* Documentation: Has two categories. Specific articles refer to the level-specific guide. Use the name “Overview” if you want it to appear when you first load in. General articles are shared amongst levels, and you can search for ones you want to include.
* Restricted/Required Properties: If there are certain concepts you require the user to have, input the type of action, and the game will automatically require gear that has that certain moveset. If you need to require specific gear, then you can also edit Required/Restricted Gear.
* Score Types: This is for generating a leaderboard after a player completes a level. You can select from types like fastest time to most damage.
<img width="2530" height="1048" alt="image" src="https://github.com/user-attachments/assets/97e4f16e-a667-47f8-aa64-8a0e03d64d2b" />


### Components

Access this tab to see the very framework of each level. Components are lego-bricks that build up each thang and level, and the component editor is where you can edit everything from AI logic to abilities that are included in your gear! These components are currently editable and creatable by admins and artisans only, but if you have knowledge of coffeescript or javascript, it is worth a look!

### Systems

This is another advanced tab that controls the “rules” of the levels. Imagine components as secondary modifiers of each thang, while systems regulate the fundamentals, like the physics, combat, and everything essential. This is also where you can change the “lifespan” of the level, which means you can change how long the maximum play-time during the run-through is. Access that property by selecting Existence and then changing lifespan. Here, you can also edit frame-rate (lower = less lag) and Random Seed, which determines when the seed number for random number generation in levels is done.

### Tasks

Each level has its own tasks tab, which lists some recommended tasks to complete. By default, there are 39 that acts as a guide for level completion. You can also add custom tasks by pressing the “Add Task” button at the bottom. Please use this to help direct your level editing experience!

### Patches

There are times where levels are made with more than one person, and many of our players spot bugs and help fix them! These “suggestions” or “patches”, are accessible in the Patches tab. If you are the level creator, you can choose to incorporate them, or reject them. Each patch will show you the patch notes + the diff view that shows the before/after of what the suggestor modified.

### Achievements

This is where you will reward players with items, gems, and XP! Unfortunately, this is only editable by admins or artisans to prevent abuse. For Chief Artisans, go to the achievements tab, -> create new achievement, and detail names. For most levels, there is a main "<LEVEL NAME> Complete" achievement, and possibly a "Bonus" one.

### Documentation

This tab will let you access the code and the description of all Components and Systems. It’s useful if you want to quickly find the code for another component to use for your own component, or just want to see how different abilities are made! You can toggle viewing the code through the “Toggle all code” button. Alternatively, you can press the “code” button under each component to just view the code for that component.
<img width="2854" height="1366" alt="image" src="https://github.com/user-attachments/assets/b47f5309-0e57-4e4d-aa51-c93dd109cc8f" />


The Top Right Buttons/Toolbar
<img width="396" height="56" alt="image" src="https://github.com/user-attachments/assets/00cef8a8-6e2b-47e8-a4a3-bd012d3dddb0" />

At the top right, you will see a variety of buttons. Here’s a rundown of what they do (from left to right):

* Left/Right arrows: Acts as Undo/Redo. You can also use CTRL Z and CRTL Y respectively.
* Artisan Submission: You can submit a level to the artisan compendium to be reviewed, and potentially incorporated. While this was a key feature for player-created levels back in early 2013~2014, it is now deprecated.
* Save Button: You can use this to save the level permanently (you can still revert changes later) If you’re editing another persons’ level, then you can include patch notes and submit a patch.
* Play Button: You can play the current version of the level (regardless of whether you saved) to see how your changes affect the level. This is extremely useful when editing a level because it negates the need to save to see updated changes.
* More Actions: The down arrow will send you to a list of more actions. You can choose to “watch” a level, which will send emails whenever someone sends a patch or changes your level. You can also choose to “Fork” a level, which is essentially cloning a level for you to edit. This is useful when you’re trying to learn the logistics of level-building, and want a template level to start with. Finally, version history is where you can access all of the previous edits, as well as revert to an older version if needed.
<img width="190" height="498" alt="image" src="https://github.com/user-attachments/assets/a7033efe-d5ce-47b2-8674-5f4fb96c6b42" />


## Building the Level

Let’s now try making our first level!

1. Start by adding a “Hero Placeholder” thang into the level. (Located in “Units”) Click on the icon, then click anywhere on the gray-screen to place one.
<img width="212" height="499" alt="image" src="https://github.com/user-attachments/assets/973972b0-83ae-4bea-89fa-d1ed7811ddde" />
2. Choose a floor from the “Floor” category. Place them in the level and make sure they don’t overlap.
<img width="576" height="950" alt="image" src="https://github.com/user-attachments/assets/07fbe7c6-9928-48a3-a0f9-8c0d3a7fe787" />
3. At this stage, it should look like this:
<img width="2818" height="1488" alt="image" src="https://github.com/user-attachments/assets/3e000f33-7277-41fb-ab0b-ece1d8c901b3" />
4. Next, add some “outline” in the level. This is to prevent units from going outside the level zone. Choose “clumps/stands” or “obstacles”
<img width="2796" height="1470" alt="image" src="https://github.com/user-attachments/assets/71262ddf-eeec-46c6-9722-74373404351c" />
5. To test what the level looks like, press the play button(<img width="58" height="50" alt="image" src="https://github.com/user-attachments/assets/115c363a-540c-46ae-aa38-e191b60f281a" />)
<img width="2540" height="1250" alt="image" src="https://github.com/user-attachments/assets/2327c9ee-8bcb-40cd-bba8-da17ebd64da2" />
6. Next, add some enemies to the level. Start by adding a munchkin and press play again.
<img width="2524" height="1150" alt="image" src="https://github.com/user-attachments/assets/967f7902-8620-4457-a3a7-87806880b767" />
7. Now go back to the editor and go to the “settings” tab and open “goals”
<img width="2818" height="1434" alt="image" src="https://github.com/user-attachments/assets/3d72525a-a864-4415-8ac6-0387036a78f0" />
8. By default there is a “defeat ogres” and “save hero” goal. Select. “hidden” in “humans-survive” goal and press delete/backspace and press play. After the level loads, put code to kill the munchkin. You should see “success” show up.
<img width="2508" height="1172" alt="image" src="https://github.com/user-attachments/assets/f9218b23-c410-431d-bfeb-2b82f19dfb41" />
9. Voila! You just finished making your first working level! Let’s go on to polish the level.

## Polishing the Level
### Starter Code

1. Starter code is vital in providing players with a sense of direction when attempting a level. Go to the “Thangs” tab and double-click Hero Placeholder. Go to the “Programmable” component and open up “plan”
<img width="2794" height="1458" alt="image" src="https://github.com/user-attachments/assets/fc958864-6614-4d3f-bf0f-9529edcd27f0" />
2. Press the + button and select “Comments”. Name the comment “Intro”, and type something you want the player to know.
<img width="2174" height="864" alt="image" src="https://github.com/user-attachments/assets/c049b04e-6673-4def-ad5d-8bd2e0bd5c02" />
3. Then, in the source code editor, replace `“Should fill in some default source”` with `<%= intro %>`(Keep the //)
4. Open up “languages” and do the same for the python code.
<img width="2132" height="760" alt="image" src="https://github.com/user-attachments/assets/b13452a0-007b-49c8-b9a5-2ecd0c4e44fd" />
5. Press play and press the <img width="94" height="124" alt="image" src="https://github.com/user-attachments/assets/bc4d7927-a1bb-4fd9-8e20-a3beec9b11a3" /> button. You should see the comment now in the player starter code!
<img width="2502" height="1160" alt="image" src="https://github.com/user-attachments/assets/48e4aee3-cc1f-4575-91aa-96fd41dffcea" />
6. Congrats! Now you can provide players with starter code!

### Hints Guide

1. Another useful way to assist players is via. the Hints Guide. Go back to the “settings” tab and open “Documentation”
1. Select specific articles
1. Press +
1. Choose a name, and add “content”
1. In the content, you should provide some help if the player is stuck.
1. Hints
1. <img width="2706" height="542" alt="image" src="https://github.com/user-attachments/assets/dce7fca6-95f7-4d0d-80f9-46e9f1fcb9e2" />
1. Press play, and you should see the “Hints” button show up!
1. InGameHints
1. <img width="2514" height="1154" alt="image" src="https://github.com/user-attachments/assets/ece7a183-d7f8-4b00-97e5-341647ce36a8" />
1. Woo! Now you can provide players with hints in-case they are stuck.

### Decoration

Without some set decoration, the level will look bland. Go back to the thangs tab, and add some decoration. To prevent collision, select the added decoration, and press Alt/Option + C to toggle off collision! With just a few minutes of adding decoration, your level will look much better!
<img width="1064" height="752" alt="image" src="https://github.com/user-attachments/assets/b4cb49d7-5d89-46ce-935d-2302b8d33e42" />

## Referee

1. The referee is a special thang that can control various aspects of the level, including waves, gold spawns, etc. If you are not familiar with JavaScript or Coffeescript, then it is recommended that you review levels using those languages before going forward. Begin by adding a referee in the editor.
<img width="2816" height="1434" alt="image" src="https://github.com/user-attachments/assets/be1531e4-5fb7-418a-8cd7-9a2a0494b8e1" />
2. Double click the referee and go to misc.Referee. Press :heavy_plus_sign: and add extraCode. (Or extraCodeJS if you’re using JS)
<img width="2156" height="504" alt="image" src="https://github.com/user-attachments/assets/4feb2f4e-54ef-413f-b1b8-f73596a85567" />
3. `setUpLevel:` Set up level, such as adding thangs before the level loads. `onFirstFrame:` Put actions to happen in the very first frame of the level here. `chooseAction:` Put actions to happen every frame here. `checkVictory:` Useful to check if a condition is met for a victory.
4. To start off, uncomment onFirstFrame, and add the following code in it and press play.

Coffeescript: `@hero.say("Hello World!")`
JS: `this.hero.say("Hello World!");`

5. On the first frame, your hero should say “Hello World!”

Here’s a list of some useful methods in the referee:

* Getting world time: CS: @world.age JS: this.world.age     
* Defining a hero: CS: @hero JS: this.hero     
* Choosing a thang by ID: CS: @world.getThangByID("ID") JS: this.world.getThangByID("ID")     
* Array of all thangs: CS: @world.thangs JS: this.world.thangs     
* Building a thang: CS: @instabuild("buildable",x,y) JS: this.instabuild("buildable",x,y)    -> Add to spawns first  
* Deal damage: CS: thang.takeDamage(damage) JS: thang.takeDamage(damage)     
* Remove from game: CS: thang.setExists(false) JS: thang.setExists(false)     
* Set goal state: CS: @world.setGoalState("goal", "state") JS: this.world.setGoalState("goal", "state")

If you are **stuck**, please feel free to ask on the [Discord](https://discord.gg/vkW2dCYaxe)! 