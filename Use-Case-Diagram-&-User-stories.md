### Use Case Diagram

![usecase-diagram](uploads/b10eb7cc83cb9e6e2788fde0b603e4db/usecase-diagram.jpeg)

### User Stories
<b>As a player, I want to start the game: </b>

Given :
 I enter a new name for the new game,

When:
 I choose the new game button in the game menu,

Then:
 the program creates a file and the game is initialized.


<b>As a player, I want to start off playing:</b>

Given :
 the game state is initialized,

When:
I start a new game, 

Then:
 we start off with an initial fund.

<b>As a player, I want to continue the game: </b>

Given:
 I already started the game at some point in the past, 

When:
 I choose the “continue” menu item in the menu ,

Then:
 the program will load the data so the program will load the game states.

<b>As a player, I want to Exit the game to the menu:</b>

Given:
 the program function properly,

When:
 I choose the Exit to menu option in the game (we pause the game),

Then:
 the program will be exited and the data will be saved.

<b>As a player, I want to Exit the game to the menu:</b>

Given:
the program function properly,

When:
 I choose the exit menu item in the menu (we terminate the game),

Then:
 the program will be exited and the data will not be saved.

<b>As a player, I want to free play:</b>

Given:
 the game state is initialized, 

When:
 we choose in the game menu the free play mode, 

Then:
 player got infinite money and the game is only bounded by their own imagination.


<b>As a player, I want to place games(buildings and attractions):</b>

1.

Given:
 I click on the ground with empty space and we have enough money for that , 

When: 
 I choose an attraction or ATM or security building or restaurant or path from the build interface,

Then:
 the attraction is built successfully.

2.

Given:
 I click on the ground with not enough space or there is already an existing construction or if we don't have enough money,

When:
 I click on the ground with not enough space or there is already an existing construction or if we don't have enough money,

Then:
 the construction is not able to be built.

<b>As a player I want to build a building for the security forces of the park:</b>

1.

Given:
 I already have an existing security building in the park or when I don’t have enough money or the place we clicked is not big enough, 

When:
 I choose the security building from the build interface,

Then:
 the security building cannot be built.

2.

Given :
 I don’t have an existing security building in the park and the place we clicked on is big enough and we have enough money for that, 

When:
 I choose the security building from the build interface, 

Then:
 the security building can be built successfully.

<b>As a player I want to specifically build a ride( like roller coaster):</b>

1.

Given:
  I click on an empty place big enough and after I set the playing fee, 

When:
  I choose a ride from the build interface,

Then:
 the ride can be built successfully.

2.

Given:
 I did not set the playing fee or if the place I choose is not big enough, 

When:
 I choose a ride from the build interface, 

Then:
 the ride can not be built successfully.


<b>As a player I want to open the park:</b>

1.

Given:
 I set the reasonable entry fee(positive number), 

When:
 I choose the option to open the park, 

Then:
 the park can be open and allow guests in.

2.

Given :
 I chose the option to open the park, 

When:
 I successfully set the right entry fee(positive number),  

Then:
 the park can be open and allow guests in.


<b>As a player I want to hire employees:</b>

1.

Given:
 I choose the option to hire security guards and if I have enough money to do that, 

When:
 that I choose the hire option in the game to hire employees in the game, 

Then:
 I got more security guards.


2.

Given:
 I choose the option to hire repairman and I have enough money to do that,

When:
 that I choose the hire option to hire employees in the game, 

Then:
 I got more repairmen in the game.

3.
Given:
 I choose the option to hire cleaner and I have enough money to do that, 

When:
 I choose to hire employees in the game,

Then:
 I got more cleaners in the game.


<b>As a player I want to destroy some building or construction:</b>

1.

Given :
 I choose an EXISTING building from the game to destroy, 

When:
 I choose an item to destroy,

Then:
 I can take it out and not have that in the park anymore.


<b>As a player I want to repair something:</b>

1.
Given :
 The thing that I choose needs repairing and when I have an available repairman and when I have enough money to do that, 

When:
 I choose the thing that I need to fix from the park, 

Then:
 I can repair the construction and it will be working right again for me.

2.
Given:
 The thing that I choose needs repairing and when I don’t an available repairman but I have enough money to do that, 

When:
 I choose to fix something in the game, 

Then:
 The repairing process is paused(probably the game will give a warning message to try fixing again when there is available repairman).

3.

Given:
 The thing that I choose needs repairing but I don’t have enough money to do that, 

When:
 I choose to fix something , 

Then:
 The repairing process is paused(probably the game will give a warning message saying not enough money, try again later)


[user_story.docx](uploads/51ce9325b36bdb7bc90da4e6f78d80fe/user_story.docx)