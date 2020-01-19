### Robot: 
This class represents a robot object from the server. in the game Gargamel.

![image](https://user-images.githubusercontent.com/57361655/72683155-7ac2ed80-3add-11ea-9759-2b63f8c15cd2.png)


The server depends on the level chosen, will let the game know how many robots are in the game and the game will initialize as many robots as needed.
Those robots will contain:

*       int id - id of the robot.
*	Point3D location - Robot x,y coordinates.
*	double 	Speed - Robot speed. 
*	int src - the robot current vertex.
*	int dest - the next vertex of the robot (-1 means robot is wait to instructions).
*	double path_len - the length of the path to the fruit. 
*	Fruit fruit - the fruit the robot goes to.
*	StringBuffer robotBuffer - String of the robot objects. 

##### Robot data structure:
* MinHeap robot_Heap - will contain a list of the shortest paths from the robot to a fruit.
* Queue<Edge> path - will be the current path in which the robot is going.



### MinHeap Data Structure: 
this data structure will contain node obj.

and sort them by the node and the weight of the fruit. 

Will support the MinHeap methods: 

push, pop, peek.

uses heapyup & heapyfudown for rearranging positions in the tree. 
