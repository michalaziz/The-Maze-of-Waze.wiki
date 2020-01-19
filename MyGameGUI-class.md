#  MyGameGUI

This class has functions that are used by both the manual class and the auto class. 
The game has 24 scenarios numbered from 0-23, each to its own graph scenario.
In the manual game the user chooses where to move the robot. Movement is made between two adjacent nodes.

**The fruit consists of the fields:**

* public DGraph d_g;
* public Graph_Algo algoGame;
* public static Graph_GUI gui;
* public String typeGame;
* public int scenario_num;
* public game_service game2;
* public Auto_Game a_g = new Auto_Game(this);
* List<Fruit> fruits_arr;
* List<Robot> robots_arr;
* public Robot r= new Robot();
* Fruit f=new Fruit();
* public Thread trd= new Thread();

**Getters/Setters of each of this fields.**

