
### Fruit Basket:
This class will represent a data structure, based on an ArrayList, of fruits in order to keep track of which fruit has been eaten.

![](https://cdn.vox-cdn.com/thumbor/MlY1bN3C1Vm_yr08FcbWkoq-U-0=/0x0:2560x1600/920x613/filters:focal(1662x443:2070x851):format(webp)/cdn.vox-cdn.com/uploads/chorus_image/image/54121337/smurfscover.0.jpg)

* ArrayList <Fruit> fruits - Array list of fruits ( the container )  
* StringBuffer fruitBuffer  - String buffer - will contain the fruits in a KML String. 

## Contractor :
1. default Contractor  - will only create the object without initializing it only starting the KML buffer the user would like to save it as KML.
2. Contractor from JSON - this constructor will know how to take a JSON string of fruits and creat them one and add them to the ArrayList the object keeps.

## Methods :

    public String end_kml()
Public method - used for constructing the tail

    public void update(game_service game, DGraph gg)
During the game, this method will refresh the fruits container.  

    public ArrayList <Fruit> gerFruitList()
The content of the fruit container.

    public int getLen()
  How many fruits are in the container.

    public Fruit getFruit(int i)
   Position in the container.

    public Fruit getMax()
  fruit with the maximum value in the container.

