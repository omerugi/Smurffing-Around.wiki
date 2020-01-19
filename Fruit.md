### Fruit:
This class represents a fruit object from the server. in the game type 1 = papa smurf  \ -1 = Smurfette.

![image](https://user-images.githubusercontent.com/57361655/72683169-97f7bc00-3add-11ea-88c3-62dc739e7b6b.png)

The server depends on the level chosen, will let the game know how many fruits are in the current time and where they are.
If a robot/Gargamel will pass over the fruit the server will know that it's been collected and will initialize a new one on the graph.

* edge_data fruitEdge - where the fruit at 
*	double value - value of the fruit
*	double type - fruit type (-1/1)
*	Point3D 	location - fruit 3D coordinates
*	String 	StartTime - time stamp of the fruit creations.
*	double id - fruit id (fruit id is the sum of the multiplication of 
