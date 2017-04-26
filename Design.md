## Development
When choosing the right framework for this project, a couple of options were considered. I consider Java my main programming language and frameworks like Spring[1] and Vaadin[2] were taken into consideration, but when it comes to cross-platform deployment Ionic seemed as a better option, as the final application is intended for users with smartphones. That decision brought me few challenges with using a new language, Typescript and developing my app in an Angular 2 framework. I must say Ionic 2 made it a bit easier.  
Development of mobile application is mostly considered as creating a new skin for the database. This is due to the fact that most of the mobile applications are database-powered apps, as they are mostly interpreting data received by database queries and apply sort of logic to that data to get user some meaningful information. This model was applied here as well and my efforts were focused heavily on data storage component of the project.

## Data storage
In search of a suitable database, the layout of rooms in GMIT buildings has been taken into consideration as well as their retriever. Graph base database is the best candidate for its better support for a connection between data (relationships), or those implicit connections indicated via foreign-keys in the traditional relational databases. As each node in the graph database model contains a list of relationship records that represent its relationships to other nodes. In this case rooms, corridors and stairways can be represented as nodes. Entry points to the building can be represented as nodes as well. In a graph database, each record has to be examined individually during a query in order to determine the structure of the data in compare to a relational database where data is stored in tables with predetermined columns of certain types and many rows of the same type of information. In this case, corridors would be represented as tables and rooms stored in the rows of an appropriate table, but searching through this kind of data structure would be taxing on resources as whole tables would have to be loaded, in compare to a graph-based database. These are much faster than relational databases for dealing with connected data. A consequence of this is that query latency in a graph database is proportional to how much of the graph you choose to explore in a query, and is not proportional to the amount of data stored.

## Navigation
One of the biggest challenges of designing and consequently implementing indoor navigation is to determine user actual position. Traditional means through GPS[3] location service has its limitation penetrating structure and is at their best under the open skies. Using such a system indoor, especially in multilevel buildings is inaccurate, beyond any meaningful usage.  

Other means to had to be considered. Bluetooth beacons can be used with applications as an indoor positioning system, these helps devices with Bluetooth connectivity such as smartphones to determine their approximate location. These broadcasting devices (beacons) are only a 1-way transmitters to the receiving device. These can be installed on predetermined locations mapped to GPS coordinates. That require some time investment to install and implement them. This project uses solution, that is applicable straight away.  

In GMIT building all doors have assigned numbers and are displayed over the top of every door. These can be used as a reference point of origin, as well as a destination point.
A user will be asked the location of room there are in, or in proximity. In the case of a student, it will be the room of the lecture, or introduction meeting, usually room 1000 and in a case of a visitor that can be an entry point to the building or nearest door they find. This also allows for the user to quickly enter new query if they got lost again, as they can enter a new search from just looking around and entering new door number from their current location. This eliminates location inaccuracy of GPS system. Navigation system is then designed to guide them from the point when they are exiting the room, this is necessary for the system to get bearings and guide them to the right direction. **User will be given specific direction from the location point as they are facing corridor and have their back to the room.**  

The actual navigation is achieved thanks to the specific functionality of a graph-based database system. Neo4j has a function to find the shortest path between two nodes, room numbers in this case and return exact path between those nodes, including relationships between every node in that path. This functionality is utilised by this project. 
 
## Database schema
Database schema was carefully created to mimic the actual layout of the building and inclue room orientation and door location.  
Bellow, we can see a section of the building layout.
![Sample layout](https://github.com/MartinRep/GMIT-Navigation/blob/master/assets/RoomsLayout.PNG)  
  

***


And here we can see a graph representation of that layout.
![DB schema](https://github.com/MartinRep/GMIT-Navigation/blob/master/assets/DB%20schema.PNG)

### Rooms
Rooms are represented as nodes, as they will be used as start and finish reference points. They are given only one label, name, which is the room number. As this name is always more the 2 digits long. It is used by the application to determine if the node is a room or corridor. Corridors are assigned numbers in the range of 1 to 99.  Other means can be implemented, like implementing label _type_ to differ room from the corridor, but name length solution is sufficient one in this case. Rooms are connected to the corridor with 2 directional relationships. One directional relationship originated from the room, the other one directed to the room originating from the corridor.  
![Room3Corridor](https://github.com/MartinRep/GMIT-Navigation/blob/master/assets/Room2Corridor.PNG)

### Corridors
Corridors are represented as nodes with only one label, name. This is the number of the corridor. As no official names of corridors are known, they have been assigned. These names are always no more than 2 characters long, to distinguish them from rooms in database queries. Furthermore, corridors are divided into the sections between junctions and stairways. Corridors have 2 directional relationships for every room, corridor. Stairways are an exception as they are connected only with one relationship per stairway node. This is explained in more detail bellow.

### Stairways
Stairways are represented as nodes and have only one label, name. This name is not unique to the stairway, but consist of direction in which the stairway is intended to be used in navigation. The only two possible names for stairway node are "down the stairs" or "up the stairs", as this name is used directly by application to display intended direction in which user is navigated when returned as resultset from the database when querying for the shortest path. Every stairway node is connected with two relationships one incoming and one outgoing. For example corridor 1 is located on ground level and corridor 10 is located on level 1. Corridor 1 is connected with directional relationship to stairway node with name label: "up the stairs" and that node is then connected with directional relationship to corridor 10. Then corridor 10 is connected to stairway node with label name: "down the stairs" which is then connected with directional relationship to corridor 1.

### Relationships between nodes
Relationships between every node have only one property "connection". This property can only be one of the four options "up", "down", "left" and "right". This connection name represents the direction in which is one connected to another. This is based on layout map and is used by the application to determine original user direction when leaving the room and consequently the direction in which user will be guided, that is determined by connection type between next nodes in the path. Direction determination is done by rotating consequent connection by current connection. A small example will help to clarify. If starting connection between room and corridor is "up", that means the exit of the room is located on north side of the room and next connection between corridors is "left", that means our corridor is connected to another one from west to east, then we process "left" as "right". That will guide the user to the right when leaving the room. Please see the table bellow.    
For **LEFT** down = left, left = straight, up = right, right = back  
For **RIGHT** down = right, left = back, up = left, right = straight  
For **DOWN** down = straight, left = right, up = back, right = left  
For **UP** down = back, left = left, up = straight, right = right  
 

### References
[1] The Spring Framework and inversion of control container for the Java platform. https://spring.io/  
[2] Vaadin is an open-source web framework for rich Internet applications. http://vaadin.com/
[3] The Global Positioning System (GPS). A space-based radio navigation system.