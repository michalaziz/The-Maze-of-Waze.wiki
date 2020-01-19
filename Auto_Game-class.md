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

