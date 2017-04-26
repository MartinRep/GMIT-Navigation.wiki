## Database
To implement database Cypher code was used as it was the most convenient way for developing and debugging. All the cypher code can be found in here: [Cypher file](https://github.com/MartinRep/GMIT-Navigation/blob/master/gmitnavDB/gmitRooms.cql)  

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
This will create 2 directional relationships between room and corridor nodes with appropriate connection types.  
`CREATE (r208)-[:Access{connection:['right']}]->(c19)`  
`CREATE (c19)-[:Access{connection:['left']}]->(r207)`  
See picture bellow, Room 208 is connected from left to right, in the layout map, to the corridor which is dark blue color. Connection points are highlighted with yellow.  
![Connection explained](https://github.com/MartinRep/GMIT-Navigation/blob/master/assets/RelationshipConnection.PNG)  

### Relationship between corridor and corridor
This will create a relationship between two corridors. This is similar to a relationship between room and corridor.  
`CREATE (c19)-[:Access{connection:['down']}]->(c18)`  
`CREATE (c18)-[:Access{connection:['up']}]->(c19)`  
**Make the corridor section division in picture bellow. This is to create navigation junctions.**  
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
As described in the design section Ionic 2 toolkit was used to implement the solution. The application was divided into 3 sections, tabs. RESTfull API is used for communication with neo4j database. That was achieved by implementing neo4j-typescript[1] package into the project. Installation is covered in Installation & User guide section.

### About tab
This tab is loaded as first and contains a short description of the application and basic user guide. GMIT logo was used as a background.  This was achieved by editing the [about.html](https://github.com/MartinRep/GMIT-Navigation/blob/master/gmitnav/src/pages/about/about.html) file and styled editing [about.scss](https://github.com/MartinRep/GMIT-Navigation/blob/master/gmitnav/src/pages/about/about.scss). Styling is done with Sass stylesheet language, which is an interpreter for CSS and makes styling easier and more effective, in my mind, than CSS. This tab is implicit as it is the only tab that doesn't require an internet connection to function properly and all other tabs fallback to this tab in the case of connection failure.  
![AboutPage](https://github.com/MartinRep/GMIT-Navigation/blob/master/assets/About.PNG)  

### Map section
This tab contains google map division. Loading animation is present on initialization to allow time for data to be fetched from the net. ngAfterViewInit() function was used to prevent undefined division usage in the code. This Ionic function makes sure that all HTML elements are initialized before any code is executed. Map division was archived by usings googles API and importing 
`<script src="http://maps.google.com/maps/api/js?key=##Custom Google API KEY###"></script>` into the [index.html](https://github.com/MartinRep/GMIT-Navigation/blob/master/gmitnav/src/index.html) file. Google maps were used as it has good support and is widely used in the development and currently has generous free quotas. To use it in the application it has to be declared as a variable. `declare var google;`  The intent of using a map tab is to generate graphics interface for the user to navigation to and around GMIT grounds. An attempt was made to implement building layout to the map by applying image overlay over the section of the map with GMIT building. That was unsuccessful so far, as implementing native javascript google API to Angular 2 framework has proven to be difficult for such a specific task as a custom overlay. Extensive research was done on this issue with the question published on forums as well.  
Current user location is marked on the map with the marker. Possible zoom out of the map is needed as default zoom is set to display only GMIT building.  
![MapTab](https://github.com/MartinRep/GMIT-Navigation/blob/master/assets/Map.PNG)  

### Navigation section
This tab contains two input search bars which are narrowing down room selection as it is typed into the input. These room numbers are fetched from the database when the tab is switched to, this makes the room list always up to date. An alert message is displayed in case of internet connection failure. Once the rooms are selected and **GET ROUTE** button pressed both inputs are hidden using *ngIf condition in .html file and list of directions is displayed.  
For communication with database neo4j-typescript types was used. Request and response have their interface format, which is as follow:  
`interface INeo4jCypherRequest {
    statements: [{
        statement: string;
        parameters?: any;
        resultDataContents?: ResultDataContents[];  }];}`  

`results: [{
        columns: string[];
        data: [{
            row: any[];
        }];
    }];
    errors: [{
        code?: string;
        message?: string;
    }];
}`

Converting response resultset was managed by nested foreach loops as that was the only way to deal with nested object arrays. This was challenging for the shortest path query. The data are then pushed into the string array to be processed into actual directions in showRoute() function.  
![DirectionTab](https://github.com/MartinRep/GMIT-Navigation/blob/master/assets/Directions.PNG)

### Data processing
This is the sample string array after it is extracted from the neo4j resultset:  
`["482", "down", "42", "right", "15", "up", "up the stairs", "up", "17", "up", "18", "up", "19", "right", "20", "down", "201d"]`  
Data is processed in a for loop starting from the second index, as the first index is origin room and the second index is the direction in which room is connected to the corridor. This was explained in the design section. Data are processed on +2 basis to work with nodes (corridors, stairways), not connections and to allow conversion of direction as that has to be done on previous/next connection model. Few conditions are implemented to make direction more user-friendly and to check if the next node isn't the last one, so message can be modified appropriately. That is well documented in actual code and can provide better understanding.

### Reference
[1] Neo4j Typescript REST Package. https://github.com/tpennetta/neo4j-typescript