# The Graph Object class: 
This class in charge of the creation of the graph itself and will be using a data structure that will contain vertexes and edges between them.
The graph will be built according to the user input, he will choose what scenario to play in.
The server will provide a JSON format and the class will break it down and build the object accordingly.

![image](https://user-images.githubusercontent.com/57361655/72683073-d8a30580-3adc-11ea-831e-022b8607e16d.png)

## Graph fields: 

* Private static final long serialVersionUID = 4L;
will set the serial version of the graph to a constant state; 

* HashMap<Integer,node_data> vertex; 
will hold the vertexes in a hash map data structure by the vertexes IDs. 

* HashMap<Integer, HashMap<Integer, edge_data>> edges; 
edges hold the edges in a hash map data structure in which the first Integer segment is the key id of the source point. 
and for each key, the sub hash map will represent all the edges going from it to the other vertexes.