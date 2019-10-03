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

# Inverting Tools
In task R1 I have to convert the all the VB codes to the C# codes, So I have used two platforms called Telerik & Roslyn code converter. Using this two platforms I converted all the VB codes to C# codes and uploaded to the Github. Those two tools are very user friendly it’s easy to use we have to just select the code language and the needed code language that we have to convert the code.
![](https://user-images.githubusercontent.com/54136895/64773825-5f2b6180-d596-11e9-8e9a-835d556abd27.png)

# VB File Description
![table 1 ](https://github.com/janyoko123/Learn2Swinn/blob/master/aaaaaaaa.png)

![Table 2](https://github.com/janyoko123/Learn2Swinn/blob/master/bbbbbbbbb.png)

**Table . Shows the description of each available VB file**

# BUG, TODO, FIXME
TODO:
- List the bugs and fix it
- Convert vb to C#
- Fix the game running from GameMain with C# code

BUGS:
- Deploy ships to unwanted tile. 
- Click High score, it would break
- Change AI option does not work.

FIXME:
- missing file: siren.wav


# Code-documentation
D8: Code Documentation 

**Description of two missing summary comments in the VB code and determining how useful the rest of the documentation is**

The Doccumented code was all complete except for two files: GameLogic.vb and GameResources.vb. Each other file contained summaries that accurately and succinctly described the purpose of a block of code. Reading through the code in GameLogic.vb suggests the file opens a new graphics window, loads the required resources, Handles the input and refreshes the screen and stays open until the user executes a close command. GameResources.vb on the other hand, has a few summary sections undocumented but the rest documented. The uncommented few seem to load various resources for the game to use such as fonts, images, music and ships. 
