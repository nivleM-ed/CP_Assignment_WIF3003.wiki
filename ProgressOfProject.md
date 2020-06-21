# **Progress of Project**
## Week 6 (27/April/2020 - 3/May/2020)
For the first week, we have started discussion on the understanding the problems presented along with ideas to create the system. We had two online calls to discuss the task assignments among the group members, logic of the code, usage of software, program design, data structures and classes. 

Committed first push - a simple logic with simple solution to the problem. This allows all members to learn and master the tools chosen while getting a sense of problem. This first commit will be improved upon with better data structure, more in-depth Thread/Executor utilization and a simple GUI visualization.

## Week 7 (4/May/2020 - 9/May/2020)
Each team member tested on different logic and data structure. Eventually, we settled with using ExecutorService for Thread pool and each pool would have to require a lock before running the method as to keep the shared data synchronized. 

Description of the logic:
The system will create a number of coordinates sequentially, then execute multiple threads with ExecutorService with a fixed thread pool. Each thread will run a Runnable class that will add a new edge until it reaches the maximum time or it fails to create an edge. When adding a new edge, the thread would have to acquire a lock. Two coordinates are randomly chosen, if both are not used yet, it means that an edge can be created successfully. If not, it is considered a failure. 

## Week 8 (10/May/2020 - 17/May/2020)
Improved on the initial logic after realizing a flaw in our understanding of the code. As this is a game, each thread will keep track of their own successes and failures. After add edge method, a token is returned. Each token contains a number to represent if an edge is successfully added, failed to be added or if there is no more available edge to be created. After each thread is finished, each thread will compare the number of successful edges and the highest successful edges will win.

Logic on termination of thread after it reaches the maximum execution time has been improved to run in each thread individually instead of an overall shutdown. The condition for the thread to continually run is **_while (failure < MAX_FAILURE && !endToken && !checkTime(start))_**. EndToken will be false if there are still available edges to me made. CheckTime method return false when the maximum execution time has not been reached.

## Week 9 (17/May/2020 - 23/May/2020)
![Prototype Demo](https://github.com/nivleM-ed/CP_Assignment_WIF3003/blob/master/WikiImages/prototypeDemo.gif)

The GIF shows a simple demo of the program without GUI.

Improved on Github Wiki for first Interim Assessment.
Started experimenting on GUI and graphics drawing with threads.

## Week 10 (24/May/2020 - 30/May/2020)
We have discussed about the GUI layout and technologies used.
![First GUI Design](https://github.com/nivleM-ed/CP_Assignment_WIF3003/blob/master/WikiImages/GUI_sample1.PNG)
In the first design, the user will be greeted with a window prompting the inputs. After the button is pressed, another window will open to show the visualization.

![Second GUI Design](https://github.com/nivleM-ed/CP_Assignment_WIF3003/blob/master/WikiImages/GUI_sample2.PNG)
In the second design, everything will be done within a window. User input will be at the top right and the results will also be shown in the same windows. We have decided to use this design as it feels neat and compact. It also allows for multiple games.

We have decided to use the in-house UI function of Netbeans for the UI of this assignment as it is straight foward.

## Week 11(31/May/2020 - 6/June/2020)
We have decided to not use the in-house UI function of Netbeans because it does not allow us to declare and define our own UI component. We created a class LinesComponent which extends JComponent. The purpose of this class is to draw lines whenever an edge is created by the worker class. The picture below shows the final user interface.
![Final GUI](https://github.com/nivleM-ed/CP_Assignment_WIF3003/blob/master/WikiImages/GUI_final.PNG)

The working prototype of the application can be seen in the GIF below.
![Working Prototype](https://github.com/nivleM-ed/CP_Assignment_WIF3003/blob/master/WikiImages/working_prototype.gif)

Different colored lines represent the different threads that create that edge. At the end of each game, the user can click the restart button to play again. There are still some issues with this prototype which are:
* Colors are only limited to 10 colors. (Which means there can only be 10 players)
* Time limit is approximate to the number the user enters (i.e. user enter a time limit of 10 seconds but the threads will end between 10 - 13 seconds)
* Validation of inputs have not been implemented (i.e. there will be no error prompt if the user enters a String instead of an Integer)
* Output is expected to show a real-time log but it does not (Due to the UI not updating the JTextArea, we can only show the last output)
The following issues are being worked on.

## Week 12 (7/June/2020 - 13/June/2020)
A finalized version of the application has been done along with an executable file for the application. Comments have been added to explain the flow of code properly.
A video was made to explain what was done along with the lessons learnt by each group members.
The video can be found [here](https://drive.google.com/drive/folders/17oCNC441NLYu7zNU2Nljek8BnnrAqI9p?usp=sharing).