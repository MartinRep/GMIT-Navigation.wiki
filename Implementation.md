## Database
To implement database Cypher code was used as it was the most convenient way for debugging. All the cypher code can be found in here: [Cypher file](https://github.com/MartinRep/GMIT-Navigation/blob/master/gmitnavDB/gmitRooms.cql)  

### Create room
This will create node room with session variable r208 and label name of value "208", which we use later on for creating connections, relationships with another node, corridor.
`CREATE (r208:Room {name:"208"})`  

### Create corridor
This will create two nodes for corridor sections with one label, name of value "19" and "18". This values were assigned, not predefined by building layout map.  
`CREATE (c19:Cooridor{name:"19"})`    
`CREATE (c18:Cooridor{name:"18"})`

### Create Stairway
This will create two stairway nodes for one stairway. Both with directions, as explained in the design section.  
`CREATE (s16d:Stairs{name:"down the stairs"})`    
`CREATE (s16u:Stairs{name:"up the stairs"})`


### Relationship between corridor and room
This will create 2 directional relationships between room and corridor nodes with appropriate connection types. We are using session variables from above.  
`CREATE (r208)-[:Access{connection:['right']}]->(c19)`  
`CREATE (c19)-[:Access{connection:['left']}]->(r207)`  
See picture bellow Room 208 is connected from left to right to corridor marked as dark blue. Connection points are highlighted.  
![Connection explained](https://github.com/MartinRep/GMIT-Navigation/blob/master/assets/RelationshipConnection.PNG)  

### Relationship between corridor and corridor
This will create a relationship between two corridors. This is similar to a relationship between room and corridor.  
`CREATE (c19)-[:Access{connection:['down']}]->(c18)`  
`CREATE (c18)-[:Access{connection:['up']}]->(c19)`  
Make the corridor section division in picture bellow. This is to create navigation junktions.  
![Corridor division](https://github.com/MartinRep/GMIT-Navigation/blob/master/assets/CorridorDivision.png)

### Relationship between corridor and stairway
First, we create stairway nodes.  
`CREATE (s16d:Stairs{name:"down the stairs"})`  
`CREATE (s16u:Stairs{name:"up the stairs"})`  
Then we connect them to appropriate corridors as explained in the design section.  
`CREATE (c17)-[:Access{connection:['down']}]->(s16d)`  
`CREATE (s16d)-[:Access{connection:['down']}]->(c15)`  
`CREATE (c15)-[:Access{connection:['up']}]->(s16u)`  
`CREATE (s16u)-[:Access{connection:['up']}]->(c17)`  
**Please see the pictures bellow.**  

![StairwayDB](https://github.com/MartinRep/GMIT-Navigation/blob/master/assets/Stairway.PNG)
![StairwayLayout](https://github.com/MartinRep/GMIT-Navigation/blob/master/assets/StairwayLayout.png)

## Application implementation
As described in the design section Ionic 2 toolkit was used to implement the solution. The application was divided into 3 sections, tabs.

### About tab
This tab is loaded as first and contains a short description of the application and basic user guide. GMIT logo was used as a background.  This was achieved by editing the about.html file. This tab is implicit as it is the only tab that doesn't require an internet connection to function properly and all other tabs fallback to it in the case of connection failure.  

### Map section
This tab contains google map division. Loading animation is present on initialization to allow time for data to be fetched from the net. ngAfterViewInit() function was used to prevent undefined division usage in the code. This Ionic function makes sure that all HTML elements are initialized before any code is executed. Map division was archived by usings googles API and importing 
`<script src="http://maps.google.com/maps/api/js?key=##Custom Google API KEY###"></script>` into the [index.html](https://github.com/MartinRep/GMIT-Navigation/blob/master/gmitnav/src/index.html) file. Google maps were used as it has good support and is widely used in the development and currently has generous free quotas. To use it in the application it has to be declared as a variable. `declare var google;`  The intent of using a map in this tab is to generate graphics interface for navigation by applying image overlay over the section of the map with GMIT building. That wasn't achieved so far, as implementing native javascript google API was unsuccessful for such a specific task. Extensive research was done on this issue with the question published on forums as well.  
Current user location is marked on the map with the marker. Possible zoom out of the map is needed as default zoom is set to display only GMIT building. 

### Navigation section
This tab contains two input search bars which are narrowing down room selection as it is typed into the input. These room numbers are fetched from the database when the tab is switched to, this makes the room list always up to date. Once the 


### Neo4j-typescript implementation



