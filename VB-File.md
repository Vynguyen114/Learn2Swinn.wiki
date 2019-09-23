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
1. TODO Line 7 of DeployementController.vb
2. TODO Line 85 of DeploymentController.vb
3. BUG Line 127 of DeploymentController.vb
4. TODO Line 159 of DeploymentController.vb
5. FIX ME Line 15 of DiscoveryController.vb
6. TODO Line 48 of DisoveryController.vb
7. TODO Line 13 of EndingGameController.vb
8. FIX ME Line 41 of EndingGameController.vb
9. TODO Line 24 of GameController.vb
10. TODO Line 35 of GameController.vb
11. TODO Line 46 of GameController.vb
12. BUG Line 74 of GameController.vb
13. FIX ME Line 66 of GameController.vb
14. TODO Line 95 of GameController.vb
15. TODO Line 12 of GameLogic.vb
16. TODO Line 6 of GameResources.vb
17. TODO Line 13 of GameResources.vb
18. BUG Line 89 of GameResources.vb
19. FIX ME Line 176 of GameResources.vb
20. TODO Line 236 of GameResources.vb
21. TODO Line 243 of GameResources.vb
22. TODO Line 257 of GameResources.vb
23. TODO Line 264 of GameResources.vb
24. FIX ME Line 18 of HighScoreController.vb
25. TODO Line 27 of HighScoreController.vb
26. FIX ME Line 50 of HighScoreController.vb
27. FIX ME Line 88 of HighScoreController.vb
28. FIX ME Line 107 of HighScoreController.vb
29. FIX ME Line 136 of HighScoreController.vb
30. BUG Line 149 of HighScoreController.vb
31. FIX ME Line 17 of MenuController.vb
32. TODO Line 54 of MenuController.vb
33. TODO Line 61 of MenuController.vb
34. TODO Line 76 of MenuController.vb
35. FIX ME Line 87 of MenuController.vb
36. TODO Line 115 of MenuController.vb
37. TODO Line 125 of MenuController.vb
38. TODO Line 138 of MenuController.vb
39. TODO Line 150 of MenuController.vb
40. TODO Line 165 of MenuController.vb
41. TODO Line 193 of MenuController.vb
42. BUG Line 204 of MenuController.vb
43. BUG Line 216 of MenuController.vb
44. FIX ME Line 231 of MenuController.vb
45. TODO Line 248 of MenuController.vb
46. TODO Line 265 of MenuController.vb
47. TODO Line 45 of UtilityFunctions.vb
48. TODO Line 68 of UtilityFunctions.vb
49. TODO Line 77 of UtilityFunctions.vb
50. FIX ME Line 100 of UtilityFunctions.vb
51. TODO Line 179 of UtilityFunctions.vb
52. TODO Line 191 of UtilityFunctions.vb
53. FIX ME Line 198 of UtilityFunctions.vb
54. TODO Line 214 of UtilityFunctions.vb
55. TODO Line 218 of UtilityFunctions.vb
56. FIX ME Line 224 of UtilityFunctions.vb
57. TODO Line 242 of UtilityFunctions.vb
58. TODO Line 257 of UtilityFunctions.vb
59. TODO Line 263 of UtilityFunctions.vb

# Code-documentation
D8: Code Documentation 

**Description of two missing summary comments in the VB code and determining how useful the rest of the documentation is**

The Doccumented code was all complete except for two files: GameLogic.vb and GameResources.vb. Each other file contained summaries that accurately and succinctly described the purpose of a block of code. Reading through the code in GameLogic.vb suggests the file opens a new graphics window, loads the required resources, Handles the input and refreshes the screen and stays open until the user executes a close command. GameResources.vb on the other hand, has a few summary sections undocumented but the rest documented. The uncommented few seem to load various resources for the game to use such as fonts, images, music and ships. 
