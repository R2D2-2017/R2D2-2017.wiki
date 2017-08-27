# *Navigation System*

## Description

System that has a database containing locations. Using a touch screen device it allows a user to select destinations that they want to visit.
Using a path finding algorithm, this module tries to calculate the optimal route from node to node and displays it on the touch screen. The system itself does not move, in fact system itself is a node. [A* is the algorithm](https://github.com/R2D2-2017/R2D2-2017/wiki/A-star-algorithm) of choice for this module.
The route is calculated based on node's connections and distances to other nodes.
The graph database containing node information is stored on an SD card in the Raspberry Pi.

When booted, the program awaits an input. You can request a path by selecting a start node and a end node. Once the input has been received, the server returns the path from the start node to the goal node.

## Current State

The current state of the development of this module:

- Node class available
- Graph class available
- Vertices class available
- Coordinates class available
- Implementation A* algorithm is done (A* is not stable and somethimes gives the wrong path)
- Implementation graph storage is done
- Implementation graph factory is done
- Touch screen is functioning
- Case made for the touch screen with a 3D-printer
- Protocol class created with commands to send between the client and server
- Nodes, path nodes and vertices can be send using a packet from SFML
- Selecting node on touch screen
- Full screen on touch screen (does not adapt by itself)
- Selecting start and end node by touch input
- SFML network library will be used, i.e. the TCP socket functionality

The following item(s) are 'should haves':
- The API is able to send a graph and a general message

_Last updated on 15/06/2017_


## Requirements

- Maximum route calculation time: 2s
- Minimum screen resolution: 320x240
- Minimum screen diagonal: 5"

## Functionalities

### External functionalities
- Plans a route between nodes
- Take user input from a touch screen (a list of nodes to visit)
- Display a calculated route based on user input

### Internal functionalities
- Consults a local graph database for node connection info

## Hardware

- [HDMI 7 inch 800x480 display](https://www.kiwi-electronics.nl/7-inch-raspberry-pi-dsi-touchscreen-display)
- [Raspberry Pi 3](https://www.kiwi-electronics.nl/raspberry-pi/raspberry-pi-3-model-b)
- [Raspberry Pi adapter](https://www.kiwi-electronics.nl/rpi-psu-5-1v-2-5a--eu-uk)
- [MicroSD card](https://tweakers.net/pricewatch/450789/samsung-evo-plus-32gb-microsdhc-card-+-sd-adapter.html)

## Software

For the creation of this module we need some software tools, 
next to the standard software tools that are used in all modules of R2D2. 
The download pages give install notes for the specific software.
The following software is used:
- [pthread](https://www.sourceware.org/pthreads-win32/index.html)(only needed on windows)
- [SFML-2.1](https://www.sfml-dev.org/download/sfml/2.1/)

## Touch screen

The on-screen graph can be moved around using the touch capabilities of the touch screen or using the mouse, though using touch is not yet working as intended. 
When touch is used and a finger is put on the touch screen, the touch screen will first detect a click and only then move the mouse around. This is a problem for how the view port works at the moment. 
This could be fixed by using the Touch library provided in the SFML library, but this has not been tested yet. Also the package manager of Raspbian only supports SFML version 2.1.0 which does not support touch yet. So to acquire the latest version of SFML it will have to be manually downloaded and built from the official SFML website. After testing this is would seem that the touch library provided in SFML 2.4 only works whit android and IOS devises. This would mean that the touch input cannot be fixed in the current SFML library. However in order to make the button presses function properly a one second delay was added before the view starts moving.


## Raspberry Pi

In this module the Raspberry Pi is set-up with the PIXEL desktop environment. SFML had been installed as a package. The installation instructions for SFML can be found [here](https://www.sfml-dev.org/tutorials/2.4/start-linux.php) 
The RPi can be connected over SSH with an Ethernet cable using the IP-address of the RPi. The Raspberry Pi has been paired with a [touch screen interface](https://github.com/R2D2-2017/R2D2-2017/wiki/Raspberry-pi-7%22-touch-screen). Information about the touch screen can be found on the linked wiki page.

## Storage format

There are two files. One for nodes and one for vertices.

The format for storing a node is: (Name)[x,y]

The format for storing a vertices is: (name)-(name)[weight]

If the entries are entered manual (this means not by utilizing the dumpGraphToDisk() function) make sure not to end the files with a newline.

## The process of storing a graph

The function dumpGraphToDisk(nodeFilePath, verticeFilePath) in the graph class can be used to save the graph to the file specified in the class.
This function will iterate over all the nodes and vertices contained in the vectors of the graph. For each element a formatted string will be made containing relevant data. Depending on the type of data (node or vertices) the data will be written to the nodes or the vertices file.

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

## Error handeling

The following checks/error handles are required to be implemented.

| Check/error handles                                      | Implemented?  |
| -------------------------------------------------------- |:-------------:|
| 1  Start and end node cannot bet the same                | Yes           |
| 2  path between nodes not possible.                      | Yes           |
| 3  no communication with server                          | Yes           |
| 4  No internet connection                                | no            |
| 5  Something went wrong on the server side               | Yes           |
| 6 Something went wrong on the client side                | Yes           |


Following there will be a small overview of the possible errors and the messages they can generate.

#### User input:

1. Check: Start and end node cannot bet the same. 

Possible error message: Start node cannot be the same as the end node. Please select a different end node.

#### Server input:

2. Check: path between nodes not possible.

Possible error message: Path is not possible because end node is outside grit of start node.

#### Communication error:

3. Check: no communication with server

Possible error message: Cannot connect to server.

4. Check: No internet connection 

Possible error message: No internet available.

#### Generic errors/checks

5. Check: Something went wrong on the server side
Possible error message: Something went wrong please re-enter your path.

6. Check: Something went wrong on the client side
Possible error message: Something went wrong please re-enter your path.


## E2E Tests, usability and availability

The following sections will explain the e2e tests for the backlog items. First however the graph some things have to be done beforehand as is specified in the next section.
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
2. If the connection with the database cannot be made:
    - The program is stopped
3. If you select a node on the touch screen:
    - The node will be turned yellow until anywhere on the screen (other than the selected node) is pressed.
    - Next to the node 2 pieces of text should appear. The first reads "Start Node" and the second "End Node".
4. If you deselect a node:
    - The selected node will turn to its original color(white with a red edge).
    - The option window will be disappear.
5. If you select that the node has to be a start destination:
    - The highlighted node will turn red.
6. If you select that the node has to be a end destination:
    - The highlighted node will turn green.
7. If you selected a start and end node:
    - Vertices between the nodes will be colored blue to show the shortest path from the start node to the end node.
8. If you click the left mouse button or touch the touch screen and move the cursor in a direction: 
    - The screen should move in that direction


### NAVSYS-03

Following will be the E2E tests for the 3rd backlog-item of the navsys module.

1. If the server is starting up:
    - The server command promt should say "Starting server..".

2. If the client is starting up:
    - On the SFML-window the text "Successfully started up" wil appear in the top left corner
    - The graph will appear together with the shutdown button.
    - The command prompt of the server should print out the following messages "Adding new client", "The server has started successfully", "You have received a package" and lastly it should say "You have received a package" again

3. If the client is started up before the server is started:
    - An error wil appear in the top left corner saying "Error occurred: Something went wrong with sending your message"
    - The system will try to reconnect every 5 seconds
	
5. If you select a node on the touch screen:
    - A option window will appear asking if the node should be the begin or end node of a path.

6. If you deselect a node:
    - The option menu should disappear.

7. If you select that the node has to be a start destination:
    - The option menu should disappear.
    - The message box on the top right should say "Selected: <node name> as start." for five seconds.

8. If you select that the node has to be an end destination before you selected a start node:
    - The message box on the top right should say "Selected: <node name> as end." for five seconds.

9. If you selected a start and end node:
    - The path between the two nodes should turn blue.
    - The start node should turn green.
    - The end node should turn red.
    - Vertices in the path should turn blue.
    - The message box on the top right should say "Calculating path: <start node> to <end node>" for five seconds.
    - The server command promt should say "You have recieved a package.".

10. If you select a node after a path is already calculated:
    - The nodes and vertices of the old path should turn to their original colour.

11. If you click on the screen with your finger:
    - The view should be centred to the place you pressed.
	
12. If you click and hold on the screen and move your finger on the window:
    - The view of the window should move in the direction your finger is moving.

13. If you press the shutdown button:
    - The graph should disappear.
    - The shutdown button should disappear.
    - A message should appear saying "Shutting Down" for one seconds.
    - The program should close.

## Backlog-items
- [NAVSYS-01](https://trello.com/c/SAQKFB9a)
- [NAVSYS-02](https://trello.com/c/Txmw31te)
- [NAVSYS-03](https://trello.com/c/7QfknBCj)

## NAVSYS choices that we made and problems that we had.

before starting, I would like to clarify that the group I worked white was given this project from a other team. This means that the first steps like the A* algorithm for pathfinding and the basic drawing of the graph was already done. The choices made when creating this are not known to me. Therefore, the main focus here will be the mouse and touch interaction and SFML’s roll in it.

### the client.

when we took over this project we quickly learned that everything ran from the clien.cc to the server the server only did the A* calculation. The only way to interact wit the server was by using command lines. We decided that our fist priority was to make this all a bit more user-friendly. Drawing of the graph was already in so all we needed to create was the ability to select what node was the end and witch the start. 

By using the command line one could already do this so all we needed to do was to add the mouse support. This meant all we really needed to was to get the mouse position and convert the vector2i to a verctor2f. than see if the vector2f falls whit in the bounds of a node if so return that node and place “the selection buttons” under it.

These buttons would enable the user to set the selected node as a start or a end point in the graph. Detecting what button is pressed is done in the same was as for the node’s. when both a end or start node is set the server calculates the best path to take this is than returned to the client and the given path is highlighted so the user can see what rout to take.  

### Mouse click and touch.

In most if not all touch devises a mouse click and a touch action are the same thing. Now when I say touch action I am talking about a single touch action (one finger) not multitouch (more than one finger). Although this will not always work as one would expect. Here I will try to explain what we ran in to when trying to integrate the raspberry pi touch screen with sfml. 
 
when we started to work on navsys there was no user interaction. In order to select a start or end node one world need to use the command line’s. so the first thing we decided to do was make user interaction possible on the drawn graph. This meant we needed to add a couple of things, for starters we needed a quick way to select nodes, when nodes where selected as a start or end node the user needed to see this and when both start and end node are selected the path between these nodes needed to drawn.

the decision was made to have selecting nodes using the SFML mouse clicks and then using the mouse position and bounding box of the button to detect what button was pressed. This was knowing that smfl touch could be interpreted as a mouse click. The way it would work was you click on a node and two buttons would appear underneath the node. One to set the node as a start point and the other to set it as the end node. After this the node would change colour and when both end and start node selected the A* algorithm would draw the path in the graph. The drawing of the path was already in so all we did was change the way of selecting the start and end node.

After a fair bit of work we had in all working and added in together. The first tests on the touch screen even seemed to work as intended. After all this we added in the functions to move the view port so that the user could freely look around the graph. As before we made it on mouse control for easy testing thinking it would work fine when switching to touch input. However when we did this sfml started behaving oddly.

Moving the screen was supposed to work as follows: press the mouse key and move the mouse when you would release the mouse key we take the moved direction and distance and move the screen accordingly. To not interrupt a node selection we gave it a bit of a waiting time before it was detected as a “move the screen action”. When trying this on the touch screen the screen would move way more than we wanted. After a bit of testing and trying we discovered that sfml would first handle the touch before moving the mouse curser accordingly. This made the calculation we did to get the moved distance and direction off by whatever distance/direction the mouse curser was moved to match the fingers position. 

The only way to properly fix this was to switch out the mouse events for the sfml touch events. After some investigating we learned that Raspbian only supports sfml version 2.1.0 which does not support touch yet. Only 2.4.0 seemed to support touch. By building the library on the pi we where able to get the latest vision running. This is where things became interesting. The touch support sfml has is not touch support for all devises its to support the ios and andriod touch library. This made it useless for the Raspbian touch screen.

Unfortunately this is where we ran out of time on the project and the moving of the screen by touch still remains unresolved it however will work using the mouse. 
