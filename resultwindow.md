# result window

this class in charge of representing the scores as a separated thread from the 
GUI thread allows keeping the game run smoothly.
Gets the level Id and the Score presentation of the user choice using the 'SimpleDB' class method 'StringForGui'. 

The constructor of the class will get all the info needed and the Run() will use the static functions of SimpleDB.
