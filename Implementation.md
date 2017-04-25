## Database
To implement database Cypher code was used as it was the most convenient way for debugging. All the cypher code can be found in here: [Cypher file](https://github.com/MartinRep/GMIT-Navigation/blob/master/gmitnavDB/gmitRooms.cql)  

### Create room
This will create node room with session variable r208 and label name of value "208", which we use later on for creating connections, relationships with another node, corridor.
`CREATE (r208:Room {name:"208"})`  

### Create corridor
This will create two nodes for corridor sections with one label, name of value "19" and "18". This values were assigned, not predefined by building layout map.  
`CREATE (c19:Cooridor{name:"19"})  
CREATE (c18:Cooridor{name:"18"})`

### Create Stairway
This will create two stairway nodes for one stairway. Both with directions, as explained in the design section.  
`CREATE (s16d:Stairs{name:"down the stairs"})  
CREATE (s16u:Stairs{name:"up the stairs"})`


### Relationship between corridor and room
This will create 2 directional relationships between room and corridor nodes with appropriate connection types. We are using session variables from above.  
`CREATE (r208)-[:Access{connection:['right']}]->(c19)  
CREATE (c19)-[:Access{connection:['left']}]->(r207)`  
See picture bellow Room 208 is connected from left to right to corridor marked as dark blue. Connection points are highlighted.  
![Connection explained](https://github.com/MartinRep/GMIT-Navigation/blob/master/assets/RelationshipConnection.PNG)  

### Relationship between corridor and corridor
This will create a relationship between two corridors. This is similar to a relationship between room and corridor.  
`CREATE (c19)-[:Access{connection:['down']}]->(c18)
CREATE (c18)-[:Access{connection:['up']}]->(c19)`  
Make the corridor section division in picture bellow. This is to create navigation junktions.  
![Corridor division](https://github.com/MartinRep/GMIT-Navigation/blob/master/assets/CorridorDivision.png)

### Relationship between corridor and stairway
First, we create stairway nodes.  
`CREATE (s16d:Stairs{name:"down the stairs"})
CREATE (s16u:Stairs{name:"up the stairs"})`  
Then we connect them to appropriate corridors as explained in the design section.  
`CREATE (c17)-[:Access{connection:['down']}]->(s16d)`  
`CREATE (s16d)-[:Access{connection:['down']}]->(c15)`  
`CREATE (c15)-[:Access{connection:['up']}]->(s16u)`  
`CREATE (s16u)-[:Access{connection:['up']}]->(c17)`  
**Please see the pictures bellow.**  

![StairwayDB](https://github.com/MartinRep/GMIT-Navigation/blob/master/assets/Stairway.PNG)
![StairwayLayout](https://github.com/MartinRep/GMIT-Navigation/blob/master/assets/StairwayLayout.png)

## Application DB API

### Google maps
### Neo4j-typescript implementation



