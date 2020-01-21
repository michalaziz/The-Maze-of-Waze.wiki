# Auto_Game

In this class we created an automatic game, which means that the robots move without outside help.
The displacement is done by an algorithm that causes the robot to choose an edge with a fruit on it.


**The fruit consists of the field:**

* public MyGameGUI my_game_gui;

**The functions are:**

* **public edge_data isFruitOnEdge(Fruit f)-** function that checks whether any fruit is on an edge.
* **public void moveRobots(game_service game, DGraph gg)-** Moves each of the robots along the edges .
in case the robot is on a node, the next destination is chosen by the the function "nextNode".
* **public int nextNode(Robot roby, DGraph g, List<Fruit> gmF)-** the function gets Dgraph ,robot and list of fruits of the node that the robot will placed on it.
* **public void addRobotAuto(List<Fruit> f)-** his function add robots to the graph. This function placed the robot next to the first fruits that found in the graph.

**Getters/Setters of each of this fields.**

**Results for the 24 auto scenarios-**
        
game 0 : 188        * * * * * *          game 13 : 367
game 1 : 766        * * * * * *          game 14 : 125
game 2 : 300        * * * * * *          game 15 : 483
game 3 : 1041       * * * * * *          game 16 : 256
game 4 : 300        * * * * * *          game 17 : 1227
game 5 : 872        * * * * * *          game 18 : 40
game 6 : 85                  game 19 : 369
game 7 : 479                 game 20 : 203
game 8 : 73                  game 21 : 470
game 9 : 636                 game 22 : 248
game 10: 235                 game 23 : 851
game 11: 2382
game 12: 79
