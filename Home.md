**Welcome to our project!**

**@authors Cohen yarden && Aziz michal**

This project based on Third project "Maze of Waze".

#  Object's classes: 

**node:** Node class represent the set of operations applicable on a node (vertex) in a directional weighted graph.

**edge:** Edge class represents the set of operations applicable on a directional edge(src,dest) in a directional weighted graph.

**DGraph:** represents a directional weighted graph. this class is the basis of a road-system or communication network in mind - and support a large number of nodes (over 100,000).

**Robot:** In this class we create a robot.

**Fruit:** This is class we create fruits.

# gameClient classes:

**MyGameGUI:** This class has functions that are used by both the manual class and the auto class. 
In addition, it contains the manual game in which robot movement is performed by pressing the user on a node.

**Auto_Game:** This class is an automatic class, the robot's movement is carried out by an algorithm that causes the robot 
to choose an edge with a fruit on it.

**KML_Logger:** this class create 24 kml files that can be loaded to google earth and view the game in a specific level this is only for auto game( including the robots and fruits to a KML file).
