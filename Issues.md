# **Issues encountered and solutions**

#### 1. Wrong comprehension of assignment. Earlier in the development, did not realized that the assignment is to create a game with the threads as players and to see which can create the most edges. In retrospect, this is quite clear as mentioned in the assignment task.
Solution: We did a meeting to re-assess what we have to do along with thinking of another approach to developing this game 

#### 2. Repeating points are being created.
Solution: A new set of logic and class were defined with the correct conditions to fix this problem. A class Coordinates is created to store 2 points symbolizing x-axis and y-axis. Another class is created to store 2 Coordinates. This is kept in an ArrayList with condition of not repeating.

#### 3. Line drawing has buffer which cause the line to buffer after the threads have finish computing the results. This causes a longer waiting time for the player.
Solution: Draw lines within the threads. After an edge is added, a line is drawn.

#### 4. Some group members have problems with wrong JDK version although correct version has been set in PATH.
Solution: Netbeans has its own settings when multiple JDK files are defined. Set to the correct version to easily solve this problem.

#### 5. A randomized colored lines for each threads cannot be done as there are possibilities of similar shades of color or color that blend with the background to be chosen.
Solution: We have opted to limit the number of player to a set amount with a list of allowed color for visualization.



	
