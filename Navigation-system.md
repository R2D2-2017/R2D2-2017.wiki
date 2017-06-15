**WIP**

# *Navigation System*

## Description
System that has a database containing locations. Using a touchscreen device it allows a user to select destinations that they want to visit.
Using a pathfinding algorithm, this module tries to calculate the optimal route from node to node and displays it on the touchscreen. The system itself does not move, in fact system itself is a node. [A* is the algorithm](https://github.com/R2D2-2017/R2D2-2017/wiki/A-star-algorithm) of choice for this module.
The route is calculated based on node's connections and distances to other nodes.
The graph database containing node information is stored on an SD card in the Raspberry Pi.

When booted, the program awaits an input. You can request a path by selecting a start node and a end node. Once the input has been received, the server returns the path from the start node to the goal node.

## Current State

The current state of the development of this module:

- Node class available
- Graph class available
- Vertices class available
- Coordinates class available
- Implementation A* algorithm is done
- Implementation graph storage is done
- Implementation graph factory is done
- Touchscreen is functioning
- Case made for the touchscreen with a 3D-printer
- Protocol class created with commands to send between the client and server
- Nodes, path nodes and vertices can be send using a packet from SFML
- Selecting node on touchscreen
- Fullscreen on touchscreen (does not adapt by itself)
- Selecting start and end node by touch input
- SFML network library will be used, i.e. the TCP socket functionality

The following item(s) are 'should haves':
- The API is able to send a graph and a general message

_Last updated on 15/06/2017_

The following checks/error handles are yet to be implemented.

| Check/error handles| Implemented?  |
| ------------------ |:-------------:|
| 1                  |no             |
| 2                  |no             |
| 3                  |no             |
| 4                  |no             |
| 5                  |no             |

### User input:

1. Check: Start and end node cannot bet the same. 

Possible error message: Start node cannot be the same as the end node. Please select a different end node.

### Server input:

2. Check: path between nodes not possible.

Possible error message: Path is not possible because end node is outside grit of start node.

### Communication error:

3. Check: no communication with server

Possible error message: Cannot connect to server.

4. Check: No internet connection 

Possible error message: No internet available.

### Generic errors/checks

5. Check: Something went wrong on the server side
Possible error message: Something went wrong please re-enter your path.

6. Check: Something went wrong on the client side
Possible error message: Something went wrong please re-enter your path.

## Requirements
- Maximum route calculation time: 2s
- Minimum screen resolution: 320x240
- Minimum screen diagonal: 5"

## Functionalities
### External functionalities
- Plans a route between nodes
- Take user input from a touchscreen (a list of nodes to visit)
- Display a calculated route based on user input

### Internal functionalities
- Consults a local graph database for node connection info

## Hardware
- [HDMI 7 inch 800x480 display](https://www.kiwi-electronics.nl/7-inch-raspberry-pi-dsi-touchscreen-display)
- [Raspberry Pi 3](https://www.kiwi-electronics.nl/raspberry-pi/raspberry-pi-3-model-b)
- [Raspberry Pi adapter](https://www.kiwi-electronics.nl/rpi-psu-5-1v-2-5a--eu-uk)
- [MicroSD card](https://tweakers.net/pricewatch/450789/samsung-evo-plus-32gb-microsdhc-card-+-sd-adapter.html)

## Software
For the creation of this module we needed a couple software tools, 
next to the standard software tools that are used in all modules of R2D2. 
On the given download pages the install notes are given for the specific software.
The following software is used:
- pthread (https://www.sourceware.org/pthreads-win32/index.html)
- SFML-2.1 (https://www.sfml-dev.org/download/sfml/2.1/)


## Backlog-items
- [NAVSYS-01](https://trello.com/c/SAQKFB9a)
- [NAVSYS-02](https://trello.com/c/Txmw31te)

## The process of creating a graph

The factory creates nodes found in the node file by executing the runNodeFactory() function and adds them to a vector of nodes.
After this process is finished the factory runs through the vertices file.

The process of creating the vertices is done by  executing the runVerticeFactory() function. By matching the given names in the file  with the nodes already stored in the graph, the vertices are constructed with the matched nodes and added to a vector of vertices.

The two functions described above return respectively a vector of nodes and a vector of vertices.
The nodes and vertices vectors of the graph are set with the output of these function. After this process the empty graph passed to the function is filled with nodes and vertices.

Until recently the graph was created by both the server and client. Now it is only done by the server. The client can then request the created graph from the server using the following two commands: command::requestNodes and command::requestVertices. This makes the server send the graph to the client so that the client can then put the nodes and vertices into a graph and save it. The way it was done previously was more CPU intensive, which is why it has been changed. It was creating a string from the vertices and node information and sending that. This information was received by the client to be put into a file. Then the client would read that file again and create a graph using the filefactory. This required a lot of extra work to be done by the CPU.

## Design choices graph-factory

The graph factory takes care of creating the graph. This class contains the following public function:

    // Param[in]nodeFilePath path to node file 
    // Param[in]verticeFilePath path to vertice file
    // Param[in]graph reference to the graph to be filled by the factory 
    // Param [out] graph g reference to the filled graph

    void createGraph(std::string nodeFilePath,std::string verticeFilePath,Graph & graph);

This function creates a graph as described above.

And the following private functions:

    // Param[in]nodeFilePath path to node file  

    std::vector<Node>  RunNodeFactory(std::string nodeFilePath);  

This function takes care of initializing the nodes of a graph at runtime by filling them with data read from the specified node file.

    // Param[in]verticeFilePath path to vertice file 
    // Param[in]nodes list of node

    std::vector<Vertice> RunVerticeFactory(std::string verticeFilePath, std::vector<Node> nodes);  

This function takes care of initializing the vertices of a graph at runtime by filling them with data read from the specified vertices file.

## Raspberry Pi

In this module the Raspberry Pi is set-up with the PIXEL desktop environment. SFML had been installed as a package. The installation instructions for SFML can be found [here](https://www.sfml-dev.org/tutorials/2.4/start-linux.php) 
The RPi can be connected over SSH with an ethernet cable using the IP-adress of the RPi. The Raspberry Pi has been paired with a [touch screen interface](https://github.com/R2D2-2017/R2D2-2017/wiki/Raspberry-pi-7%22-touch-screen). Information about the touchscreen can be found on the linked wiki page.

## Storage format

There are two files. One for nodes and one for vertices.

The format for storing a node is: (Name)[x,y]

The format for storing a vertices is: (name)-(name)[weight]

If the entries are entered manual (this means not by utilizing the dumpGraphToDisk() function) make sure not to end the files with a newline.

## The process of storing a graph

The function dumpGraphToDisk(nodeFilePath, verticeFilePath) in the graph class can be used to save the graph to the file specified in the class.
This function will iterate over all the nodes and vertices contained in the vectors of the graph. For each element a formatted string will be made containing relevant data. Depending on the type of data (node or vertices) the data will be written to the nodes or the vertices file.

## Design choices graph-input

The graph input takes care of handling user input to the graph.
This class contains the following public functions:

    // param[in] graph&  
    void getNodeEntryFromScreen(Graph & graph);  

This functions handles node input from the terminal.

    // param[in] graph&  
    void getVerticeEntryFromScreen(Graph & graph);
  
This functions handles vertices input from the terminal.

## The process of adding a node or vertices entry

The user is asked to enter specific data into the terminal.
This data is then used the create the corresponding node or vertices which is then added to the graph passed to the function.

## Available commands

So far the newly implemented protocol has the following commands:
- none
- requestNodes
- responseNodes
- requestVertices
- responseVertices
- requestPath
- responsePath

The none command was created for the compiler. It gave warnings about initialization if a command was created but not initialized. Every request or response sent to a server or client must contain one of these commands to make sure the system knows what kind of data to send or receive.

These enum type names have been chosen because they indicate what information is being sent with ease. Using numbers or a string might not make it as clear what is asked of the client or server. Seeing command::requestVertices in the code makes it very easy to see that it is checking for a command that indicates that (in this case) a client wants the vertices of a graph.

## Using packets

In SFML the `sf::Packet` can be used to create packets to send back and forth over the network between server and clients. These packets can be filled with information using the `operator<<` for a `sf::Packet` and the item you are trying send. The `operator<<` has been overloaded for the following classes: Node, PathNode, Coordinate, (struct) StartEndNoteData, (enum class) command and Vertice. They can be used to fill the packet with data.

The same can be done to get data from a packet. In that case the `operator>>` should be used. These operators have also been overloaded for the classes mentioned above. The operators can be created for other data types as well if needed. Another `operator>>` that has been implemented is one for sending vectors. The so far implemented types of vectors are: PathNode, Node and Vertice. This has been done to make sending the vertices and nodes for a graph using a packet very easy to do. The `operator<<` for those vectors has also been implemented.

This way of communicating between client and server has been chosen because it makes sure that both systems have the exact same data to work with. This gives the system all the options the classes have. Using a string or something else to give data means you would need to construct the string and take it apart again to put it in the correct data format. This costs extra CPU time and is not necessary. 

## Selecting node

A node can be selected by using the touch screen or the mouse. When a node is selected it will turn yellow. When a node has been selected, 2 buttons will appear under the node. The user can press either one of these buttons to select whether the selected node is the start or the end of the route that the server needs to calculate. 

To deselect the node, the user can select another node (this will make this the new selected node and deselect the previous node) or you can press a empty space on the screen to have nothing selected. When nothing is selected the buttons to select the start or end node will be transparent (invisible). When a node is selected the buttons will move to be under this selected node and they will turn visible again. When the button is invisible they will not work.
  
## Touchscreen
The on-screen graph can be moved around using the touch capabilities of the touchscreen or using the mouse, though using touch is not yet working as intended. When touch is used and a finger is put on the touchscreen, the touchscreen will first detect a click and only then move the mouse around. This is a problem for how the view port works at the moment. This could be fixed by using the Touch library provided in the SFML library, but this has not been tested yet. Also the package manager of Raspbian only supports SFML version 2.1.0 which does not support touch yet. So to acquire the latest version of SFML it will have to be manually downloaded and built from the official SFML website.

## Unit test 1 adding and saving nodes and vertices

Add the following nodes to the node file.  
(Make sure to not end the file with a newline)  
Nodes:  
(A)[0,1]  
(B)[1,2]  
(C)[4,0]  
(D)[0,2]  

Add the following vertices to the vertices file.   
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

The following code can be utilized to test the module:

    #include "iostream" //With the normal arrow like brackets it disapears on the wiki  
    #include "graph.hh"  
    #include "graph-factory.hh  
    #include "graph-input.hh"  

    GraphInput input = GraphInput();  
    GraphFactory factory = GraphFactory();  
    Graph g = Graph();  
    factory.createGraph(“nodeFilePath”,”verticeFilePath”, g);  
    input.getNodeEntryFromScreen(g);  
    input.getVerticeEntryFromScreen(g);  
    g.dumpGraphToDisk(nodeFilePath,verticeFilePath);  


Test conditions:  

After the user has booted the RPi, the client can be launched from the command line.

When the user enters a number to select a starting node, the system shows a message that says the user needs to select an end node.

When the user enters a number to select an end node, the system lists all nodes it passes through to get from the start to the end

When the user enters invalid numbers to select a node, it will return a message saying that that node doesn't exist.

When the user enters the same start and end node, the system will only list the selected node as the path (so no error message)

When the user starts up the client side, it will make a connection with the server side, and show that it has connected by displaying an information message about the connection on screen.

## E2E Tests, usability and availability

The following sections will explain the e2e tests for the backlog items. First however the graph some things have to be done beforehand as is specified in the next section.

### Graph

Before  running the test make sure the database contains the following graph:  
This is done by pasting the following nodes and vertices in their corresponding  files. 
(make sure to not end the files with a newline)  

Nodes:  
- (A)[0,1]  
- (B)[1,2]  
- (C)[4,0]  
- (D)[0,2]  
- (E)[5,5]  
- (F)[1,4]  
- (G)[3,4]  
- (H)[2,3]  
- (I)[5,3]  
- (J)[7,3]  
- (K)[6,4]  
- (L)[6,2]   
- (S)[1,0]  
- (M)[3,5]  

Vertices:  
- (A)-(B)[3]  
- (A)-(D)[4]  
- (A)-(S)[7]  
- (B)-(A)[3]  
- (B)-(D)[4]  
- (B)-(H)[1]  
- (B)-(I)[4]  
- (B)-(S)[2]  
- (C)-(L)[2]  
- (C)-(S)[3]  
- (D)-(A)[4]  
- (D)-(B)[4]  
- (D)-(F)[5]  
- (E)-(G)[2]  
- (E)-(K)[5]  
- (F)-(D)[5]  
- (F)-(H)[3]  
- (G)-(E)[2]  
- (G)-(H)[2]  
- (H)-(B)[1]  
- (H)-(F)[3]  
- (H)-(G)[2]  

### NAVSYS-01

Steps that have to be taken (in order):
1. Check if the file on the server with the nodes and vertices is correct.
2. Start the server
    - The terminal window with the server should now show "Starting server"
3. Start the client
    - The terminal window with the server should now show "New client hype"
    - The terminal window with the server should now show "Hooray, you received a package" twice
    - A secondary window should open and show the full graph with nodes(circles), names and vertices(lines)
    - In the terminal window with the client the following line should appear "press Left to enter route information"
4. While looking at the screen that is showing the graph and having it selected, press the arrow left key
    - The client terminal should show "name of start node>".
5. Type  "B" and hit enter.
    - The client terminal should show "name of end node>".
6. Type "K" and hit enter
    - The client terminal should now show "The path is: B --> H --> G --> K"
    - The server terminal should now show "Hooray, you received a package"

### NAVSYS-02

These tests use the same graph as specified in the e2e tests for NAVSYS-01. Make sure that the graph in the node.txt and vertice.txt files are the same as the one specified at NAVSYS-01

1. If the system is plugged in:
    - A database connection is made and the text "Connection with database has been made" will appear on the SFML window for 3 seconds.
2. If the connection with the database can not be made:
    - The program is stopped
3. If you select a node on the touchscreen:
    - The node will be turned yellow until anywhere on the screen (other than the selected node) is pressed.
    - Next to the node 2 pieces of text should appear. The first reads "Start Node" and the second "End Node".
4. If you deselect a node:
    - The selected node will turn to it's original colour(white with a red edge).
    - The option window will be disappear.
5. If you select that the node has to be a start destination:
    - The highlighted node will turn red.
6. If you select that the node has to be a end destination:
    - The highlighted node will turn green.
7. If you selected a start and end node:
    - Vertices between the nodes will be coloured blue to show the shortest path from the start node to the end node.
8. If you click the left mouse button or touch the touchscreen and move the cursor in a direction: 
    - The screen should move in that direction


### NAVSYS-03

Following will be the E2E tests for the 3rd backlog-item of the navsys module.

1. If the system is plugged in:
    - A database connection is made and an echo will appear in a messagebox on the SFML window.
2. If the connection with the database can not be made:
    - Every 5 seconds the system will try to connect again and an echo will appear in the messagebox on the SFML window.
3. If you select a node on the touchscreen:
    - The node will be turned yellow untill anywhere on the screen (other than the selected node) is pressed.
    - A option window will appear if the node has to be a start or end node.
4. If you deselect a node:
    - The selected node will turn to it's original color.
    - The option buttons will become invisable.
5. If you select that the node has to be a start destination:
    - The selected node will turn green.
6. If you select that the node has to be a end destination:
    - The selected node will turn red.
7. If you selected a start and end node:
    - The path between the two nodes will turn blue.
8. If you click and hold on the screen and move your finger on the window:
    - The view of the window will move in the direction your finger is moving
9. If you press the shutdown button:
    - The program will close.
