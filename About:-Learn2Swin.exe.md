1. [Team and Title details](#Team-and-Title-details)
2. [Gameplay overview](#Gameplay-overview)
3. [Rules of the Game](#Rules-of-the-Game)
4. [Screens and flow](#Screens-and-flow)
5. [User interface](#User-interface)
6. [Assets](#Assets)
6. [Coding Standards](#Coding-standards)

# Team and Title details
This is group 3 from the tutorial class 4 of Swinburne University of Technology. The team has four members following by:
1.	Vy Nguyen (101578430)
2.	David Stare (102079989)
3.	Ashen Forseka (102238586)
4.	Andrew Andrew (1019029097)

Our group seeks for originality and little bit fun from doing this project so we customised it a little bit to make the game does not look boring and old-fashioned. Instead of taking sea and battleships as our theme, we chose it to be swimming pools and floats. Furthermore, we perfect our idea with the name: Learn2Swinn – a little mix between “Swinburne” and “Swimming” word. That is where the “Learn2Swinn.exe” become our official name for this game.


# Gameplay overview
## Goal
The goal of the game is try to come up with a strategy to get all your people in the floaties on the pool.
Players can move floaties to different positions to get your people into the opponent's floaties.

## Brief instruction how to play the game
Lean2Swinn is a pool party-themed game. There will be four small Gudetama floats with one hole, three Pusheen medium size floats with three holes and 2 large Doge with five holes. Each player has to place all of them on the swimming pool and when they start the game, they will just see the other player's blank swimming pool. The players have to guess float location to save their people.

There are 3 different kind of ships that each player will be given during the start of the game:
* Gudetama, one hole
* Pusheen, three holes
* Doge, five holes

During the start of the game, each player will secretly place their floats on the pool with strategy. Floaties can be placed horizontally or vertically. Players are not allowed to move their floaties once the game has begun. Players will take turn help a person from their side to get on the opponent’s float safely. For every time a person jumps, the grid where they landed will be marked with either a red flag or a white flag automatically. Red flag indicates that you guessed one grid right, while white flag means no float exists on that grid.

# Rules of the Game

1.	Players should take turns to throw their person.
2.	Each player can only throw one person each turn.
3.	When you place the floats, you can not overlap them.
4.	Player can not place float out of the pool.
5.	Float can be put horizontally or vertically.
6.	Player can not throw another person on the grid they have thrown before.
7.	Winner wins when they successfully place everyone safely on the opponent’s floats.
8.	Winner gets one point every match they win.


# Screens and flow

![](https://raw.githubusercontent.com/janyoko123/Learn2Swinn.exe/master/Game%20screens%20and%20flow.PNG)
**Table 1.** Shows all the important information of Learn2Swinn.exe's screens and flow 
# User interface

To help the players interact with the game easier, we focused most on graphical user interface. The players can place the floats at wherever legal spots on the swimming pool. Players can toggle the float position to vertical or horizontal by entering letter “T” on their keyboard. Our swimming pool will set with 9x9 grids and placed on the right of the UI. While “Player 1” or “Player 2” text, floats and number of float need to be placed will be put on the left. Following by the input button named “All set”. This picture underneath demonstrates our brief demo GUI idea.

![Brief Learn2Swinn.exe GUI](https://github.com/janyoko123/Learn2Swinn.exe/blob/master/48BF8EA2-AE93-4502-9F1D-9CB31FF64397.jpeg)
**Picture 1.** Demonstrates brief GUI for Learn2Swinn.exe


# Assets
**Game Background** - ![background](https://user-images.githubusercontent.com/54136895/63913599-088d3600-ca74-11e9-9047-af7ac320fc0d.PNG)


**Float Images** -
 ![Ships](https://user-images.githubusercontent.com/54136895/63913682-5a35c080-ca74-11e9-9101-bbd32f812eb2.PNG)


**Audio files**

For Float placement - https://www.audioblocks.com/stock-audio/splash-3-sound-effect.html

Correct Hit - http://soundbible.com/2186-Water-Drops.html

Incorrect hit - http://soundbible.com/1830-Sad-Trombone.html

If Player Lose - http://soundbible.com/1049-Monster-Laugh.html

If Player Win - http://soundbible.com/1003-Ta-Da.html

# Coding-standards
Coding Standards

D5: Coding conventions:

There are many coding conventions available to use. But setting out on this task, I decided to look
for one that best applied to out project.

Across my research, I found that the purpose of a coding convention is to make the code as readable
as possible. This comes from a variety of factors:
- Commenting (where and how often?)
- Appropriate Indentation
- Code grouping (how to organise code into blocks. Also avoid deep nesting etc)
- Naming conventions (for sql: keywords should be all caps, consistent temporary names)
- DRY principle
- Creating a limit on line length
- File and folder organisation
- Object oriented programming or procedural
Source (1)



For the commenting, it is appropriate to add them in the development process. This will ensure that
the developers are not confused by each other’s code segments and don’t have to waste time
reading through the code to figure out how it works. Too many comments however, will make the
document muddled and harder to read. Therefore, I believe the appropriate convention is to
comment any blocks of code and avoid commenting single line statements. For the indentation,
whether spaces or tabs are used does not matter that much. Only if the chosen style is consistent
throughout. Therefore, the chosen convention is tabs. The code should be written in blocks. With
each block responsible for a specific purpose in the program. Every line in a block should relate to
the functionality of the block. This will make identifying problems easier as code relating to one
problematic aspect will be located close together. For naming conventions, it is similar to
indentation in that there is no one perfect convention except to use the selected one consistently.
For the naming convention, camel-back notation is appropriate as all members in the group have
experience and are used to that convention. The DRY principle will be incorporated in the
convention as it will ensure only vital code is used. The DRY principle stands for “Don’t Repeat
Yourself” and is a rule of thumb that states: a developer should not repeat pieces of code if it can be
done automatically. This will ensure that any problem will be easier to find as there will not be any
redundant/extra code. Another convention to consider is to limit the line length. This encourages
the developers to write short, succinct and only necessary code. This also relates to the DRY
principle. This will also make reading the code easier as all the information is close together. File and
folder organisation is also very important as it will enable the team to keep track of all our progress.
It will also limit the possibility of losing files or work. Finally, for this project we have decided on
using object oriented programming as the example files are written in that style.
Sources:
1) https://code.tutsplus.com/tutorials/top-15-best-practices-for-writing-super-readable-code--
net-8118



 