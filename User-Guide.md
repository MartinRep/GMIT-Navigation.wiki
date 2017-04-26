# Installation 
A few components have to installed to make this project up and running. For the Ionic project to be cloned from git repository and rebuilt first we need to install a **Node.js**[1] from [Node.js](https://nodejs.org/en/download/)  

### Ionic
Then go to your CLI[2] and run `npm install -g ionic cordova` if you have node.js and ionic installed please make sure you they are to date version by running the same command. 

### Repo clone
I recommend installing [GIT](https://git-scm.com/downloads) and cloning repository to local drive using CLI.  
First, choose project folder then run clone command.  
`git clone https://github.com/MartinRep/GMIT-Navigation.git`  
Alternatively, project can be downloaded as zipped file from [https://github.com/MartinRep/GMIT-Navigation](https://github.com/MartinRep/GMIT-Navigation)  

The project needs to be rebuilt first, as packages from [package.json](https://github.com/MartinRep/GMIT-Navigation/blob/master/gmitnav/node_modules/neo4j-typescript/package.json) were not included in git repo by .gitignore.  
To do this, run these commands in the project folder `npm init` and then `ionic state restore`

Make note of **GMIT-Navigation/gmitnav/node_modules/neo4j-typescript/** folder. This folder is manually copied from git repo to the project and as today was not included in npm packages.  

### Neo4j
To set up a local database please download neo4j free community edition from [https://neo4j.com/download/](https://neo4j.com/download/)  
After successful installation run neo4j client on **GMIT-Navigation/gmitnavDB/** folder. Please use username: _neo4j_ and password: _gmitNav_ to get access to the database, if prompted.  
Alternatively, you can recreate database in your own folder by running content of a  [Cypher file](https://github.com/MartinRep/GMIT-Navigation/blob/master/gmitnavDB/gmitRooms.cql) in the neo4j browser.  
If you choose to manually recreate the database please make note of your username and password combination as you will have to be modify [navigate.ts](https://github.com/MartinRep/GMIT-Navigation/blob/master/gmitnavDB/gmitRooms.cql) file.

## Launch of an app
Now everything should be ready to launch the Ionic application in your browser.
Simply run `ionic serve` in the project folder and new browser window should launch with About page of the application.  

### Google maps API key
If you having problem to display map in the google section, that can be due to google maps API key which is hardwired in the [GMIT-Navigation/gmitnav/src/index.html](https://github.com/MartinRep/GMIT-Navigation/blob/master/gmitnav/src/index.html)  
You can fix it by acquiring a new key from [https://developers.google.com/maps/documentation/javascript/get-api-key](Google maps API) and replacing the string in script import line.  
`<script src="http://maps.google.com/maps/api/js?key=HERE GOES THE API KEY">`

# User Guide.
Implicit About tab will give you short instruction how to use the application. Please use the tab bar to navigate between tabs.  

![AboutTab](https://github.com/MartinRep/GMIT-Navigation/blob/master/assets/About.PNG)  

### Map tab
When using map section, you might need to zoom out using pinch gesture, +/- keys or your scroll mouse button to see your current location, as map zoom is set by default to focus on GMIT estate.

### Navigation tab
When using navigation section start typing location room number, these are listed bellow every input bar and narrow down when you start typing. Please be aware that list of rooms are currently limited and database haven't been updated to be able to query all rooms, yet.

### Directions
Follow the directions displayed with starting your route by facing corridor and having your back to the original location room.

## Current Bugs
When the room number is mistyped in navigation tab and corrected to correct one, the app will still display _room mishmash_ error. This is due to room list is being filtered as typed and overwritten by results. This will be addressed in next version. To do correction you need to reenter _Navigation_ tab, by clicking on it. This will reset the tab.  


## References
[1] Node.js® is a JavaScript runtime built on Chrome's V8 JavaScript engine.  
[2] CLI. A command-line user interface, also known as a console user interface.  
[3] npm. npm is the default package manager for the JavaScript runtime environment Node.js.