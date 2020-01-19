# Smurfing Around

This project is a mini-game build for OOP class at Ariel University.
Using a server that manages the game a contain level (0-23) the user can pick a level to play and should it be an automated game (using algorithm) or a manual.
After playing the user will also have the option to export the game to KML then show the game played on google earth, the graph will be shown on Ariel landscape and the game will run around the university and the city.


The server will then provide the game info that contains -
1. Graph - a directed graph (AKA DGraph) build from vertexes (AKA NodeV) and edges (AKA Edge) each.  

![Hnet-image (1)](https://user-images.githubusercontent.com/57187365/72687363-b83b7100-3b05-11ea-8d82-a25f5a21c202.gif)


2. Robots - the robots (in this game Gargamle) will have a speed path to walk and value that based on how many fruits they collected.

![Gargamel](https://user-images.githubusercontent.com/57187365/72687899-16b71e00-3b0b-11ea-8391-d2c62cab2f13.png)
![r_i_n7](https://user-images.githubusercontent.com/57187365/72687854-ac9e7900-3b0a-11ea-87c9-346a65ce670b.gif)


3. Fruits - the fruits (in this game the smurfs) will have a type ( -1 -> papa smurf. 1 -> Smurfette) value and location on the graph.

![giphy (1)](https://user-images.githubusercontent.com/57187365/72687883-ee2f2400-3b0a-11ea-811d-4cd2779cd860.gif)
![image](https://user-images.githubusercontent.com/57361655/72683169-97f7bc00-3add-11ea-88c3-62dc739e7b6b.png)


## Game concept
Gargamel the evil wizard has found the smurfs village and trying to catch as many smurfs as he can! 
Manual - the user will pick a level and then can pick the next vertex to move to, using the Dijkstra algorithm to calculate the shortest path to the selected vertex the game will move Grgamle and once landed will let the user pick again.
Auto - using an algorithm (details in WiKi) the game will move Grgamle to try and collect as many smurfs as it can.

Example:


### Avrage scorce:

lvl--------Points

0--------178

1--------802

2--------363

3--------1324

4--------611

5--------1066

6--------85

7--------578

8--------178

9--------664

10--------251

11--------3013

12--------79

13--------359

14--------213

15--------394

16--------211

17--------1544

18--------52

19--------395

20--------200

21--------496

22--------292

23--------1237






## Map Of Site:
1. NodV class.
2. Edge class.
3. Dgraph class.
4. Algo graph class.
5. Robot class.
6. Fruit class.
7. Fruit basket class.
8. kmlmaker class.
9. GUI User manual.

