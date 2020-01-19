# The Algorithms class:



This class is in charge of the implementation of graph features and holds implementations of the graph_algorithems interface.
 
## Features :

--------------------------------------------------


### 1. Checking Strong Connection in the graph :   

A directed graph is called strongly connected if there is a path between each pair of vertices of the graph.

#### working explanation:
Using the BFS algorithm the function checks if between random points of the graph there is a path in which all vertexes have been visited. 
if all vertexes been visited it returns true;  
  

### 2. shortest_path / shortest_path_dist:

this method algorithm is based on the Dijkstra algorithm for finding the shortest path between two points in the graph. 

there are two features to this method :
 
* returning the path itself. 
* returning the cost of the shortest path between the points. 

  

### 3. TSP traveling salesman (only this algorithm not restricted in the number of times to visit a vertex).

The method calculates the relatively short path between given target points, basically calculates the shortest, by cost, path to visit all points. 

#### working explanation:

in given targets list of vertexes from the graph, the algorithm will shuffle the target points and calculate using the Dijkstra algorithm the shortest path between t1-->t2 t2-->t3 ... tn-1-->tn (t==target) each time in a new order.
by the end of each iteration, it will check if the new arrangement of the points created a less costly path if so it will save the new path and continued checking other new arrangements of possible paths. 
at the end of the 68 new arrangements of the target points, it will return the shortest path by cost he found. 

### 4. initialize a graph from a file: 
this method will take a graph file and deserialized it to a graph object. 


### 5. save a graph to file: 
this method will take a graph object and serialized it. 


