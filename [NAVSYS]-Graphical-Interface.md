## Choice of library  
Before beginning to program the interface, we've had to decide which library to use for drawing. The two main options we came up with were SFML and Qt. After a short discussion the choice was made to use SFML as we had no experience with QT, whereas we'd already worked with SFML in the past and it has all the features we needed. On top of this, the NAVSYS API needed some kind of networking library, which SFML contains aswell, so there would be no need for an additional library to be included for the API.

## Drawing the map  
The map is a graph that consists of a number of nodes connected by vertices. Each node is represented by a white circle with a red outline. In the future this outline will be able to change colour when a node is selected to give user feedback.  
Each vertice is represented by a white line between the nodes. The screen objects are drawn in such a way that the nodes lie on top of the vertices, covering the connection points.  
The background of the map is currently completely black, so there is nothing hindering the view of the nodes and vertices.