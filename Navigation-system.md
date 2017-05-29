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

The implementation of the graph storage and factory are in progress. 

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