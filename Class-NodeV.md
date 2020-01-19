# The Vertex Object class: 
 
This class in charge of the creation of the vertexes in the graph. 

![image](https://user-images.githubusercontent.com/57361655/72683419-eb6b0980-3adf-11ea-92a7-d6e1981a156c.png)


## vertex fields: 

* my_id  -  the unique ID of the vertex.
* point  - will be a Point 3D object that will hold the coordinates.
* weight -  the weight of the vertex
* tag  - will be used to determine if the graph is strongly connected / path from one vertex to the other.

## Constructors: 

the program support the following constructors for a creates a new vertex:
1. input: x coordinate, y coordinate, and vertex weight. (weight Not in used to the user).
2. input: x coordinate, y coordinate.
3. input: Point 3D 
