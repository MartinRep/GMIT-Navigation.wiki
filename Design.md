
## Data storage
In search of a suitable database, the layout of rooms in GMIT buildings has been taken into consideration as well as their retriever. Graph base database is the best candidate for its better support for a connection between data (relationships), or those implicit connections indicated via foreign-keys in the traditional relational databases. As each node in the graph database model contains a list of relationship records that represent its relationships to other nodes. In this case rooms, corridors and stairways can be represented as nodes. Entry points can be represented as nodes as well. In a graph database, each record has to be examined individually during a query in order to determine the structure of the data in compare to a relational database where data is stored in tables with predetermined columns of certain types and many rows of the same type of information. In this case, corridors would be represented as tables and rooms stored in the rows of an appropriate table, but searching through this kind of data structure would be taxing on resources as whole tables would have to be loaded in compare to a graph-based database. These are much faster than relational databases for connected data. A consequence of this is that query latency in a graph database is proportional to how much of the graph you choose to explore in a query, and is not proportional to the amount of data stored.

## Navigation
One of the biggest challenges of designing and consequently implementing indoor navigation is finding users actual position. Traditional means through GPS[1] location service has its limitation penetrating structure and is at their best under the open skies. Using such a system indoor, especially in multilevel buildings is inaccurate, beyond any meaningful usage.  

Other means to had to be considered. Bluetooth beacons can be used with applications as an indoor positioning system, these helps devices with Bluetooth connectivity such as smartphones to determine their approximate location. These broadcasting devices (beacons) are only a 1-way transmitters to the receiving device. These can be installed on predetermined locations mapped to GPS coordinates. That require some investment and effort to install them. The more simple solution, the one applicable straight away is possible now.  

In GMIT building all doors have assigned numbers and are displayed over the top of every door. These can be used as a reference point of origin as well as a destination point. This design took this approach. 
A user will be asked the location of room there are in, or in proximity. In the case of a student, it will be the room of the lecture, or introduction meeting, usually room 1000 and in a case of a visitor that can be an entry point to the building or nearest door they find. This also allows for the user to quickly enter new query if they got lost again, as they can enter a new search from just looking around and entering new door number from their current location. This navigation system is designed to guide them from when they are exiting the location room, as it is necessary for the system to get bearings and guide them to the right direction. **User will be given specific direction from the point they are facing corridor and have their back to the location room.**
 
## Database schema
Database schema was created to mimic the actual layout of the building.  
Bellow, we can see a section of the building layout.


And here we can see a graph representation of that layout.


### Rooms
Rooms are represented as nodes, as they will be used as beginnings and end reference points. They are given only one label, name, which is the room number. This name is always more the 2 digits long. It is used by the application to determine if the node is a room or corridor. Other means can be implemented, like implementing label of type, but name length solution seemed as the right one for this case. They are connected to the corridor with 2 directional relationships. One directional relationship originated from the room, another one directed to the room.

### Corridors
Corridors are represented as nodes with only one label, name. This is the number of the corridor. As no official names of corridors came to my knowledge, they were assigned. Those are always no more than 2 characters long, to distinguish them from rooms in database queries. Furthermore, corridors are divided into the sections between junctions and stairways. Corridors have 2 directional relationships for every room, corridor. Stairways are an exception as they are connected only with one relationship per stairway node. This is explained in more detail bellow.

### Stairways
Stairways are represented as nodes and have only one label, name. This name isn't unique to the stairway, but consist of direction in which they are intended to be used for navigation. The only two possible names for stairway node is "down the stairs" or "up the stairs". As this name is used directly by application to display intended direction in which user is navigated. They are connected 


# Ionic app structure

## Google maps


### References
[1] The Global Positioning System (GPS). A space-based radio navigation system.