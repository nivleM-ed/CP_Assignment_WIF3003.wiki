This repository is for our **WIF3003: Concurrent Programming** Assignment. 

# **Assignment Description**

You are required to build a simple game using multithreading. The game (your program) accepts three arguments, n, t and m, where n >> t. After receiving the arguments, the program will sequentially create n random points. The points are floating point (floats or doubles) coordinates in a 1000 x 1000 region. NO two points should overlap. Each point is represented as an object containing the coordinates.

After that, your program will launch t threads. Each thread will randomly pick a pair of points to add an edge between them. Use an appropriate data structure to store the pair of connected points. However, NO point should be connected with more than one other point, i.e. each point could be used to form at most one edge (locking needed when forming an edge).

The program will run for m seconds, or when any one thread has failed to form a single edge after 20 attempts. Display the number of edges each thread was successfully created.

__________________________________________________________________________________________________________________________

# **Group members and responsibilities**

| Members  | Matrics No | Responsibilities |
| ------------- | ------------- | ------------- |
| MELVIN ANAK EDWARD TUAH  | WIF170076 17196350/1  | <ul><li>Group Leader</li><li>Classes & Data Structure</li><li>Threads & Executor</li></ul> |
| ANDRE TAI WEI XIANG  | WIF170021 17120601/1 | <ul><li>Classes & Data Structure</li><li>Graphical User Interface (GUI)</li><li>User Inputs</li><li>End Data Sets</li></ul> |
| MUHAMAD SYAFIQ BIN ABDUL RAZAK | WIF170091 17063673/1  | <ul><li>Classes & Data Structure</li><li>Graphical User Interface (GUI)</li><li>Data Visualisation</li><li>Graphical Buffer</li></ul> |
| GONG CHENYUE | WIF170710 17195251/1 | <ul><li>Classes & Data Structure</li><li>Logic (Executor with Timer)</li></ul> |

__________________________________________________________________________________________________________________________

# **Project Planning**

![Agile Development](https://hackernoon.com/drafts/6t8232hs.png)

For this assignment, we have decided to use Agile software development with prototyping. With this method, we can break the assignment into a few parts and work incrementally. The table below shows our scheduled plan on the different tasks.

| ID | Task Name | Week 6 | Week 7 | Week 8 | Week 9 | Week 10 | Week 11 | Week 12 | Week 13 |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1 | Problem Analysis | ✓| | | | | | | |
| 2 | Tools Selection & Mastering| ✓| ✓| | | | | | |
| 3 | Preliminary System Design | ✓| ✓| ✓| | | | | |
| 4 | Initial Prototype Development | ✓| ✓| ✓| | | | | |
| 5 | Detailed System Design | | | ✓| ✓| ✓| | | |
| 6 | System Testing and Evolution | | | | ✓| ✓| | | |
| 7 | System deployment | | | | | ✓| ✓| | |
| 8 | Documentation & Wiki Report| ✓| ✓| ✓| ✓| ✓| ✓| ✓| ✓|

__________________________________________________________________________________________________________________________

# **Selection of development tool**
For this assignment, we use Java to program our system. To enable a more collaborative environment, we have opted to use **JDK 11 (release 11.0.7)** and **Apache NetBeans IDE 11.3** as the IDE of choice. By standardizing the JDK and IDE we are able to share our works with disregards to dependency or incompatibility issues. JDK 11 is the latest most stable version and it allows us to use Java Utils such as Threads and Concurrent. Apache NetBeans IDE 11.3 was chosen as it is not only a simple and powerful IDE but it also has its own built in GUI builder with Swing.

**GitHub** is used to enable sharing of codes for development and this also allows us to create a Wiki/Report for our assignment. **Microsoft Teams** is our main communication space where we can communicate easily through chats and calls. 
__________________________________________________________________________________________________________________________

# **Progress of Project**
## Week 6 (27/April/2020 - 3/May/2020)
For the first week, we have started discussion on the understanding the problems presented along with ideas to create the system. We had two online calls to discuss the task assignments among the group members, logic of the code, usage of software, program design, data structures and classes. 

Committed first push - a simple logic with simple solution to the problem. This allows all members to learn and master the tools chosen while getting a sense of problem. This first commit will be improved upon with better data structure, more in-depth Thread/Executor utilization and a simple GUI visualization.

## Week 7 (4/May/2020 - 9/May/2020)
_TO DO (WILL BE UPDATED EVERY END OF WEEK)_

__________________________________________________________________________________________________________________________
# **Program Design**
_TO DO_

__________________________________________________________________________________________________________________________
# **Issues encountered and solutions**
_TO DO_

__________________________________________________________________________________________________________________________