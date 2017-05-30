**WIP**

# *Navigation System*
---

## Description
System that has a database containing locations. Using a touchscreen device it allows a user to select destinations that they want to visit.
Using a pathfinding algorithm, this module calculates the optimal route from node to node and displays it on the touchscreen. The system itself does not move in fact it itself is a node on the graph. [A* is the algorithm](https://github.com/R2D2-2017/R2D2-2017/wiki/A-star-algorithm) of choice for this module.
The route is calculated based on node's connections and distances to other nodes.
The graph database containing node information is stored on an SD card in the Raspberry Pi.

## Current State
There are classes available for the nodes, graph, vertices and coordinates. 

The implementation of the A* algorithm is done. 

The implementation of the graph storage and factory is done. 

The API implementation is in progress, it has been decided the SFML network library will be used, i.e. the TCP socket functionality. For now, the only thing it is able to send is a graph and a general message. For the future it is a good idea to implement more functionality, with more API commands and a general message, where something like [this](https://developers.google.com/protocol-buffers/docs/cpptutorial) might be a good start.

The implementation of drawing the graph is in progress. 

The Raspberry Pi is set up and running with the PIXEL desktop environment. SFML works and modules can be built. It is possible to connect to the Pi over SSH with an ethernet cable using IP address 192.168.42.1. The touch screen has not yet been delivered.

## Requirements
- Maximum route calculation time: 2s
- Minimum screen resolution: 320x240
- Minimum screen diagonal: 5"

## Functionalities
### External functionalities
- Plans a route between nodes
- Take user input from a touchscreen (a list of nodes to visit)
- Displaying calculated route based on user input

### Internal functionalities
- Consults a local graph database for node connection info

## Required hardware
- [HDMI 7 inch 800x480 display](https://www.kiwi-electronics.nl/7-inch-raspberry-pi-dsi-touchscreen-display)
- [Raspberry Pi 3](https://www.kiwi-electronics.nl/raspberry-pi/raspberry-pi-3-model-b)
- [Raspberry Pi adapter](https://www.kiwi-electronics.nl/rpi-psu-5-1v-2-5a--eu-uk)
- [MicroSD card](https://tweakers.net/pricewatch/450789/samsung-evo-plus-32gb-microsdhc-card-+-sd-adapter.html)

## Backlog-items
- [NAVSYS-01](https://trello.com/c/SAQKFB9a)
- [NAVSYS-02](https://trello.com/c/Txmw31te)

-----------------------------------

## Design choices graph-factory

The graph factory takes care of creating the graph. This class contains the following public functions:


-Param[in]nodeFilePath path to node file,  
-Param[in]verticeFilePath path to vertice file,  
-Param[in]graph reference to the graph to be filled by the factory,  
-Param [out] graph g reference to the filled graph,  
void createGraph(std::string nodeFilePath,std::string verticeFilePath,Graph & graph);

And the following private functions:

Param[in]nodeFilePath path to node file  
std::vector<Node>  RunNodeFactory(std::string nodeFilePath);  

This function takes care of initializing the nodes of a graph at runtime by filling them with data read from the specified node file.


Param[in]verticeFilePath path to vertice file,  
Param[in]nodes list of node,  
std::vector<Vertice> RunVerticeFactory(std::string verticeFilePath, 		
						     std::vector<Node> nodes);  

This function takes care of initializing the vertices of a graph at runtime by filling them with data read from the specified vertice file.

#### Storage format

There are two files. One for nodes and one for vertices.

The format for storing a node is	 (Name)[x,y]
The format for storing a vertice is (name)-(name)[weight]

If the entries are entered manual (this means not by the dumpGraphToDisk() function) make sure not to end the files with a newline.

#### The process of creating a graph

The factory creates nodes found in the node file by executing the runNodeFactory() function and addes them to a vector of nodes.
After this process is finished the factory  runs through the vertice file.

The proces of creating the vertices is done by  executing the runVerticeFactory() function. By matching the given names in the file  with the nodes already stored in the graph, the vertices are constructed with the matched nodes and added to a vector of vertices.

The two functions described above return respectivly a vector of nodes and a vector of vertices.
The nodes and vertice vectors of the graph are set with the output of these function. After this process the empty graph passed too the function is filled with nodes and vertices.

#### The process of storing a graph

The function dumpGraphToDisk(nodeFilePath, verticeFilePath) in the graph-class can be used to save the graph to the specified files 
This function will iterate over all the nodes and vertices contained in the vectors of the graph. For each element a formatted string will be made containing the necessary data to rebuild the graph on next start up. Depending on the type of  data(node or vertice) the data  will be written to the nodes or the vertices file.


## Design choices graph-input

The graph input takes care of handling user input to  the graph.
This class contains the following public functions:

param[in] graph&  
void getNodeEntryFromScreen(Graph & graph);  

This functions handles node input from the terminal.

param[in] graph&  
void getVerticeEntryFromScreen(Graph & graph);
  
This functions handles vertice input from the terminal.

#### The process of adding a node or vertice entry

The user is asked to enter specific data into the terminal.
This data is then used the create the corresponding node or vertice which is then added to the graph passed to the function.

##Unit test 1 adding and saving nodes and vertices

Add the following nodes to the node file.  
(Make sure to not end the file with a newline)  
Nodes:  
(A)[0,1]  
(B)[1,2]  
(C)[4,0]  
(D)[0,2]  

Add the following nodes to the node file.   
(Make sure to not end the file with a newline)  

Vertices:  
(A)-(B)[3]  
(A)-(C)[7]  
(B)-(E)[3]  
(B)-()[1]  
(C)-(B)[3]  
(C)-(A)[7]  
(D)-(C)[3]  
(D)-(A)[1]  

include:  

#include <iostream>  
#include "graph.hh"  
#include "graph-factory.hh  
#include "graph-input.hh"  

execute this code  

GraphInput input = GraphInput();  
GraphFactory factory = GraphFactory();  
Graph g = Graph();  
factory.createGraph(“nodeFilePath”,”verticeFilePath”, g);  
input.getNodeEntryFromScreen(g);  
input.getVerticeEntryFromScreen(g);  
g.dumpGraphToDisk(nodeFilePath,verticeFilePath);  


Test conditions:  
After entering a new node, a new vertice and saving the graph  The data which was  entered in the txt files before running this unit must still be there.   
After entering a new node,,a new vertice and saving the graph  The new node and vertice entered by the user must be appended to the original node and vertice files.  
