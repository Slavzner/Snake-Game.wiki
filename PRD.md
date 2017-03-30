# Snake-Game Product Requirements
## Introduction
The Snake Game should be a game capable to run on Windows OS as a standalone application. It should present a Graphic User Interface, and keyboard control.
## Phase I
### Game rules and controls
The game rules are the same as of the classic Snake. The game Board is a square area 20x20 tiles. The Snake is moving within the game Board. The player controls the Snake by the arrow keys. The Snake moves forward constantly. **In the future, the non-square game Board should be supported.**

The game goal is to eat the Food that appears in random locations within game board. The Snake is built of segments, and grows with every Food eaten. The initial Snake size is 1 segment. The segment size equals to a single Board tile size.
In addition, the Snake speed grows with every Food eaten. 

A collision with any object except the Food (for example, the Board limits or the Snake's tail) terminates the game. For every Food eaten, the player earns a point. At the end of game, the total points count is displayed.
### GUI
At the first phase, the game can use the WinForms and GDI Graphics for user interface representation. **In the future, the GUI is going to be switched to another graphics platform.**

The Snake segments are represented by green squares. **In the future, the Snake segment shape and color should be able to be changed dynamically.** 

The Food is represented by a red square. **In the future, the Food shape and color should be able to be changed dynamically.** 

The Board tile is represented by a white square. **In the future, there will be different tile types (e.g. walls) of different shapes and colors.** 
## Phase II
To be continued...
