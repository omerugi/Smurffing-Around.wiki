## Auto-game algorithem


This Method is in charge of the algorithm in which
the automatic player will move the robots. 
the algorithm work as followed: 
Using local path saver (hash <robot id, queue - 'the next nodes in the path'>
each iteration all the robots will calculate all the paths && costs to all the fruits. 
each robot will save the paths in his structure using a minimum heap.
the robots that the minimum cost to a same fruit will check who is less costly to go to this fruit. 
the robot in which the path to the fruit is cost more then the other robot will pop this path from his heap. 

 in the end each robot will hold a single fruit path. 
  in the end the local hash will be updated to the new path chosen to the robot.


![N-A2nG](https://user-images.githubusercontent.com/57187365/72687819-6ea15500-3b0a-11ea-95a3-055cfbed318a.gif)
